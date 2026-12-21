# RFC 0200 - Regional artifact copies for in-cloud readers
* Comments: [#0200](https://github.com/taskcluster/taskcluster-rfcs/pull/200)
* Proposed by: @cmongr

# Summary

Let the queue redirect artifact downloads from GCP clients to a copy of the artifact in a bucket of the
client's own region, when such a copy exists and is known to be good. Everything else keeps today's
behaviour (redirect to the CDN).

The queue gains three generic, opt-in pieces:

1. a GCP-aware region resolver that trusts only the client address appended by the load balancer;
2. a small registry of regional copies, keyed on `taskId/runId/name/region`, with an API to register and
   expire copies;
3. a redirect rule in `getArtifact` / `getLatestArtifact`: registered, unexpired copy in the client's
   region and regional copies healthy -> 303 to the regional bucket; otherwise unchanged.

Making the copies (which artifacts, when, verification) is done by a separate copier that is the only
writer of the regional buckets. The queue does not care how copies are made, only which ones exist.

![Download path with regional copies](0200-regional-artifact-copies/download-path.png)

## Motivation

On firefox-ci, the artifacts CDN is one of the largest items of the deployment's cloud bill, and most of
what it serves never leaves Google Cloud:

* The CDN serves ~330 TiB/day on average (14 days, 2026-11-24..12-07; ~440 TiB on busy weekdays,
  ~145 TiB on weekends).
* On 2026-12-02, **82% of the CDN bytes went to GCP workers**: us-central1 47%, us-west1 18%, us-east1 15%,
  northamerica-northeast1 3.5%. Azure was 11%, the Mozilla data center 5.6%, everything else ~1%.
* Those GCP workers pay CDN egress to read a GCS bucket that is also in Google Cloud. Reads from a bucket
  in the same region as the reader are free; reads from the US multi-region bucket into a US region are
  billed at about the same rate as the CDN, so skipping the CDN alone mostly moves the cost.
* Docker images, toolchains and fetches are **~65% of the GCP bytes** (234 of ~362 TiB on 2026-12-03),
  and they are read many times: 38 docker images carry 90% of the image bytes and ~500 toolchain
  archives carry 90% of the toolchain bytes (14 days of CDN logs).

The queue already has a "skip the CDN when the client is in the bucket's region" path
(`generateS3Url` in `services/queue/src/artifacts.js`), but its resolver only knows AWS EC2 ranges, and
firefox-ci sets `ARTIFACT_REGION: us`, which no range carries, so it never applies.

Serving the hot kinds from same-region copies would take roughly half of the CDN egress bytes off the CDN
(estimate below), with no change to workers or tasks.

### Why not something simpler

These were measured on firefox-ci (2026-12-02/03) before proposing this:

* **GCP workers skip the CDN and read the multi-region bucket directly** (possible today with
  `x-taskcluster-skip-cdn: true`): saves only the small difference between two per-GiB rates. Useful as a
  first step (see Rollout), not as the solution.
* **Per-worker caches:** docker images are already cached per worker. MOZ_FETCHES are not, but GCP workers
  are short-lived (median 2 task runs, 0.4 h), so a perfect per-worker cache would remove ~31 TiB/day
  (~8.5% of GCP bytes).
* **Pre-seeding worker images with the hot set:** the hot set changes too fast. Yesterday's top 100
  objects carry 49% of today's GCP bytes, a week-old set only 3%. On 2026-12-03, 46 of the top 100 objects
  were first read that same day, and `docker-image-ubuntu2404-test` alone appeared in 12 versions
  (branches, projects, successive autoland versions). Rebuild frequency is not something we control.
* **Copying on read** follows whatever versions are actually being read, with no list to maintain.

### Prior art, and what went wrong

Taskcluster ran three regional mirrors before (summary of pmoore's investigation):

* **proxxy** (2014-2018): nginx cache per data center for Buildbot. Corrupt downloads and timeouts closed
  trees; it stopped being needed.
* **s3-copy-proxy** (2015-2016): copied on first request and made other requests wait; broke gzipped
  artifacts, could not fall back once streaming, depended on fragile hosting (tree closures).
* **cloud-mirror** (2016-2019): blocked first fetches up to ~30 s, corrupt copies "poisoned" later jobs,
  copier backlogs, separate hosting (Heroku, Docker Cloud, Redis), a single maintainer. Turned off after a
  Redis outage closed the trees.

Each went after small AWS inter-region transfer costs, and the operational burden won.
The design below is shaped by those failures:

| Past failure | This proposal |
|---|---|
| Requests waited for a copy | No request ever waits: no copy registered means a CDN redirect, as today |
| Corrupt or partial copies served | A copy is registered only after size and checksum match the source; unregistered copies are never served |
| Mirror outage closed trees | One kill switch; redirects to regional buckets stop automatically when the copier is unhealthy |
| Separate hosting, one maintainer | Runs in the main deployment, with an owning team named in this RFC (see Open questions) |
| Savings never measured | Measured per phase from CDN logs and per-bucket billing |

# Details

## 1. GCP region resolver

* New resolver alongside `EC2RegionResolver`, loading Google's published ranges
  (`https://www.gstatic.com/ipranges/cloud.json`, refreshed periodically like the EC2 one) and returning
  the GCP region of a client, or null.
* **Client address:** today `request-ip` trusts `X-Client-IP` and the leftmost `X-Forwarded-For` entry,
  which the client controls. The new resolver must use the address appended by the Google load balancer
  (the second-to-last `X-Forwarded-For` entry for Google's external HTTPS load balancer; to confirm for
  the firefox-ci ingress), configured explicitly per deployment. A spoofed address could otherwise send a non-GCP client to a regional bucket, which
  would be billed as internet egress.
* Config: `REGIONAL_COPIES_REGIONS` (list of enabled regions), the trusted-proxy hop count, and the
  bucket name per region.

## 2. Registry of regional copies

* New table, separate from `queue_artifacts` (no change to that table, its size or its expiry job):

  | Column | Type | Notes |
  |---|---|---|
  | `task_id` | text | |
  | `run_id` | int | |
  | `name` | text | artifact name |
  | `region` | text | e.g. `us-central1` |
  | `content_length` | bigint | verified size |
  | `checksum` | text | verified checksum (e.g. GCS crc32c) |
  | `created` | timestamptz | |
  | `expires` | timestamptz | short, see Expiry |

  Primary key `(task_id, run_id, name, region)`. Access through stored functions only, like the rest of
  the queue (`create_regional_copy`, `get_regional_copy`, `expire_regional_copies`).
* **Size:** only hot kinds are copied, each for a few days. On 2026-12-02 GCP workers read ~516 distinct
  docker images, ~3,900 toolchain objects and ~370 fetches; with 4 regions and a 2-day expiry the table
  stays in the tens of thousands of rows.
* **Read path cost:** one primary-key lookup, done only when (a) regional copies are enabled, (b) the client
  resolves to an enabled region, and (c) the artifact name matches a configured pattern. All other requests
  are unchanged.

## 3. API

* `queue.registerRegionalCopy(taskId, runId, name, region, {contentLength, checksum, expires})`:
  idempotent. Scope `queue:register-regional-copy:<region>`, granted only to the copier's client.
  Rejected if the artifact does not exist, is not `storageType: s3`, or `expires` is later than the
  artifact's own expiry.
* `queue.removeRegionalCopy(taskId, runId, name, region)`: for the copier, or an admin purging a bad copy.
* `queue.regionalCopiesHeartbeat(region)` (or a field updated by `registerRegionalCopy`): records the last
  successful copy per region, used for the health check below.

## 4. Redirect rule

In `replyWithArtifactDownload`, for `storageType: s3` only:

1. If regional copies are disabled (kill switch), or the client region is null or not enabled, or the
   name does not match the configured patterns -> today's behaviour.
2. If the region's last successful copy is older than a configured threshold (copier unhealthy) ->
   today's behaviour.
3. If a registered, unexpired copy exists for `taskId/runId/name/region` -> 303 to the regional bucket.
   Regional buckets are private; the queue returns a short-lived signed URL (as it already does for the
   private bucket), so a regional object cannot be fetched without going through the queue.
4. Otherwise -> today's behaviour.

`x-taskcluster-skip-cdn` keeps its meaning. `getArtifactContent` and `storageType: object` are unchanged.

## 5. Copier

Deployment-specific, not part of the queue (see Ownership). Requirements:

* **Only writer** of the regional buckets (IAM: the copier's service account is the only one with write
  access; the queue's identity can only sign read URLs).
* **What to copy:** artifacts whose names match configured patterns (initially `public/image.tar.zst`,
  then `public/build/*.tar.zst` / `*.tar.xz` toolchain and fetch archives). Two possible triggers, see
  Open questions: Pulse (`artifact-created` + run resolution, copy every matching artifact into each
  enabled region) or read-driven (CDN request logs show which artifacts GCP clients in a region read).
* **When:** only after the producing run has resolved and the last upload URL can no longer be used.
  For `s3` artifacts, upload URLs are valid for 45 minutes and `createArtifact` is refused once a run is
  resolved, except for `exception` runs (25 more minutes). So: resolved + 45 min for `completed` /
  `failed` runs; resolved + 70 min, or skipped, for `exception` runs.

  ![When an artifact is safe to copy](0200-regional-artifact-copies/when-safe-to-copy.png)

* **How:** server-side GCS rewrite from the main bucket to the regional bucket, preconditioned on the
  source generation seen at the start; then compare the copy's size and crc32c with the source. Register
  only if they match; otherwise delete the copy and retry later. A failed or slow copy only means the
  artifact keeps coming from the CDN.
* **Backlog control:** bounded work queue, newest and most-read artifacts first; dropping work is safe.
* **Health:** heartbeat to the queue after successful copies; alerts on copy failure rate and backlog.

## 6. Expiry

* Registry `expires` = min(now + 2 days, artifact expiry), configurable.
* Regional buckets delete objects after 3 days (GCS lifecycle rule), so the queue never points at a
  deleted object.
* An hourly queue cron (`expireRegionalCopies`) deletes expired rows. The table is small, so this is cheap.

## 7. Security

* **Level isolation is unchanged:** a copy has the same `taskId/runId/name` as its source, is only ever
  served for that exact key, and only the copier can write it. A task cannot write into a regional bucket
  or register a copy.
* **Poisoning:** prevented by verifying size and checksum before registering, and by copying only after
  the source can no longer change.
* **Chain of trust:** unaffected; CoT verifies sha256 against the signed chain-of-trust artifact, not the
  URL.
* **Client address spoofing:** see the resolver section. Regional objects are served through short-lived
  signed URLs only.

## 8. Compatibility

* No change for workers, tasks, or clients: they keep calling the queue and following the 303.
* Off by default; deployments that do not configure regional copies see no behaviour change, no new
  table reads, and no new dependencies.

## 9. Alternative: build this on the Object Service

RFC 120 lists cloud-mirror's "cross-region replication and cache management" as something the Object
Service would absorb. The queue handles `s3` and `object` artifacts side by side, so only the worker pools
that produce the copied artifacts would need to upload with `storageType: object`
(`createObjectArtifacts` in generic-worker). That is a per-worker setting and those pools are shared: on
2026-12-02, images, toolchains and fetches were 2.6% of the tasks of `gecko-3/b-linux-docker-amd`. So either
everything those pools upload becomes `object` (installers and logs included), or these tasks move to pools of
their own.

What it would replace in this RFC:

* The copy delay: `finishArtifact` says when an upload is complete, so there is no need to wait for upload
  URLs to expire. (The S3-style backend's PUT URLs also stay valid for 45 minutes after that; a finished
  object is immutable by contract.)
* The redirect rule and the lookup of copies would live in an Object Service middleware instead of the queue.

What would still have to be written: the client region detection, the record of which copies exist, the
copier, the regional buckets, the kill switch and the health check. The Object Service has no replication
today; its only non-test middleware is `cdn`.

What adopting it needs first, from the current code:

* pass the client's address (or region) from `queue.getArtifact` to `object.startDownload`, a small change;
* `CdnMiddleware` only implements `downloadRequest`, while `queue.getArtifact` uses `startDownload`, so
  `object` artifacts fetched through the queue would currently bypass the CDN. Azure, data center and
  other external readers need `startDownloadRequest` implemented as well;
* GCS is only supported through its S3 emulation, without `Content-Disposition` for HTML artifacts
  ([taskcluster#4748](https://github.com/taskcluster/taskcluster/issues/4748));
* production experience on firefox-ci: in a sample of one task from each of 72 task queues (2026-12-17), no
  artifact used `object` (733 were `s3`), and generic-worker's object artifact test against real services is skipped
  ([taskcluster#6308](https://github.com/taskcluster/taskcluster/issues/6308)).

The registry is keyed on `taskId/runId/name/region` in both cases. Which of the two to build is an open
question, see below.

## Expected effect (firefox-ci, estimates)

* Copy candidates (images, toolchains, fetches) are ~65% of GCP bytes.
* Bytes read before a copy can exist: 10% of candidate bytes are read less than 45 min after the
  producing run resolved, 15.7% less than 2 h (images 6.4% / 10.0%, toolchains 13.3% / 21.0%; 2026-12-03).
* First read of an object in each region stays on the CDN; negligible given ~10^4 reads per hot object.
* With all 4 regions and copies at resolved + 45 min: ~58% of GCP bytes, i.e. **roughly 45-50% of all CDN
  egress bytes**, move to free same-region reads.
* Phase 1 alone (us-central1, docker images only): ~13% of GCP bytes, ~11% of CDN egress bytes.
* Added costs: regional storage for a few days of hot objects, copy operations, and multi-region -> region
  transfer once per object per region. Small next to the bytes moved; measured in phase 1.

## Rollout

0. (optional, independent) GCP workers read the multi-region bucket directly, via the new resolver or
   `x-taskcluster-skip-cdn`. Exercises client detection, the trusted address and the CDN fallback.
1. us-central1 only, docker images only, kill switch on. Measure: CDN bytes by client region (CDN request
   logs), regional bucket egress and operations, copy failures, share of image reads served regionally.
2. Add toolchain and fetch archives.
3. Add us-west1, us-east1, northamerica-northeast1.

At any step, turning the kill switch off returns to exactly today's behaviour.

## Open questions

* **Ownership.** Proposed split, to confirm with the teams involved:
  * Taskcluster (generic, off by default): resolver, registry and API, redirect rule, kill switch, health
    check, expiry cron.
  * firefox-ci side: the copier, the regional buckets and IAM, the configuration that enables it, running
    in the existing deployment with the usual alerting and a named owning team.
* **Copy trigger:** Pulse-driven (copy every matching artifact to every enabled region after resolution;
  simple, no dependency on CDN logs, copies some objects that are never read in a region) or read-driven
  (only what GCP clients in a region actually read; needs the CDN request log pipeline).
* **Queue or Object Service** (section 9): add the lookup and redirect to the queue as described here, or
  build them as an Object Service middleware and move the producing pools to `object` artifacts. This also
  depends on whether the Object Service is to be kept
  ([taskcluster#5074](https://github.com/taskcluster/taskcluster/issues/5074)).
* **Copy delay**, if built in the queue: resolved + 45 min (exception runs skipped or + 70 min).
* **Name patterns** for the first phases, and whether non-firefox-ci deployments want them configurable
  per deployment or per project.
* **Azure:** out of scope here (11% of CDN bytes); the same registry could serve an Azure region later.

# Implementation

* <tracker bug>
* <queue PRs>
* <infrastructure PRs (regional buckets, IAM)>
* Implemented in Taskcluster version ...
