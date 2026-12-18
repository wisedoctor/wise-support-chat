# WISE Support — Business Continuity & Disaster Recovery (BCP/DR)

**Document class:** Business service architecture + operational recovery reference  
**Service:** WISE Support (Chatwoot-based customer-support operations)  
**Primary hostname:** `support.wisehealth.in`  
**Status:** Recovery baseline documented; production BCP/DR readiness is still in progress  
**Last updated:** 2026-12-18  
**Companion record:** [WISE Support Dress Rehearsal Environment Change Log](./WISE-SUPPORT-DRESS-REHEARSAL-ENVIRONMENT-CHANGELOG-2026-10-02.md)

---

## 1. Executive purpose

WISE Support provides a unified workspace for support representatives to handle customer/patient enquiries arriving through supported communication channels, including website live chat, Telegram and email.

This document has two purposes:

1. Explain the service in business and functional terms: what each component does, how customers and support representatives experience it, and what a service interruption means.
2. Provide a reusable recovery reference so that a replacement compute instance can be provisioned and the service restored without repeating the original forensic investigation.

The temporary AWS recovery VM is a continuity environment, not the intended permanent home. The target is to be able to move the service to an OCI Always Free-eligible VM with **2 OCPUs and 4 GB RAM**, subject to actual regional capacity, shape eligibility, boot-volume limits and measured workload suitability.

This document is not evidence that every channel or production control has passed. It distinguishes verified recovery facts from pending validation and future standardisation.

## 2. Business service and user experience

### 2.1 What the service provides

Chatwoot is the central support workspace. Customers contact WISE through a channel they already use; support representatives work from a consolidated inbox rather than operating a separate tool for every channel.

Typical support workflow:

1. A customer sends a message through a connected channel.
2. The channel integration delivers the event to Chatwoot.
3. Chatwoot identifies or creates the contact and conversation.
4. The interaction is persisted in PostgreSQL.
5. The conversation appears in the relevant team inbox for a support representative.
6. The representative replies from Chatwoot.
7. Chatwoot sends the response back through the originating channel.

This workflow is channel-dependent. A working Chatwoot web page does not prove that a particular provider integration, webhook, mailbox or customer-facing widget is working.

### 2.2 Channel responsibilities

| Channel | Customer experience | Integration responsibility | Recovery proof required |
|---|---|---|---|
| Website live chat | Customer uses the website chat widget | Widget configuration, public Chatwoot endpoint, browser/WebSocket connectivity | Fresh visitor message appears; agent reply returns to widget |
| Telegram | Customer messages the designated Telegram bot | Bot identity/token, Telegram webhook, Chatwoot Telegram inbox, background processing | Inbound and outbound message E2E using the intended bot |
| Email | Customer emails the support address | Mailbox/provider ingress and outbound delivery configuration | Receive and reply to a controlled test email |
 
The existing WISE Support bot **@wescura_support_bot** and rehearsal bot **@wise_chatwoot_poc_bot** are separate identities. Never substitute one bot token, webhook or inbox for the other. During infrastructure recovery, do not change Telegram webhook ownership unless a separately approved channel cutover explicitly requires it.

### 2.3 What support representatives need

At minimum, a usable support service requires:

- secure agent sign-in;
- access to the correct account and inbox;
- customer/contact and conversation history;
- reliable inbound message arrival;
- reliable outbound replies;
- correct assignment and availability behaviour;
- access to message attachments where applicable.

Supervisors additionally need user/inbox administration and visibility into operational workload. These are business acceptance outcomes, not merely container-health checks.

## 3. Architecture explained in business terms

### 3.1 Component responsibilities

| Component | Plain-language role | Business significance |
|---|---|---|
| Nginx + TLS | Public front door and secure traffic router | Makes the service safely reachable at the support hostname; forwards normal HTTP and WebSocket traffic to Chatwoot |
| Chatwoot Rails web process | The application and user experience | Serves the agent workspace, APIs, login, inboxes and conversation views |
| PostgreSQL 16 + pgvector | Durable system of record | Stores accounts, users, contacts, conversations, messages, inboxes, assignments and application configuration |
| Redis 7 | Fast coordination and queue/cache service | Supports background-job queues and other transient coordination; it is not the durable conversation database |
| Sidekiq worker | Background operations processor | Executes queued jobs such as asynchronous channel processing, notifications and other work outside the immediate browser request |
| OCI Object Storage (S3-compatible) | Durable attachment/object store | Stores uploaded and channel-related files referenced by Chatwoot Active Storage metadata |
| External channel providers | Communication networks | Telegram, email provider and website widget deliver messages to/from customers |
| DNS | Public service naming | Maps `support.wisehealth.in` to the currently active ingress |
| Monitoring and backups | Operational assurance | Detects failures and enables recovery to a known point |

### 3.2 How a message moves through the service

**Inbound example — Telegram enquiry**

`Customer → Telegram → configured webhook → Nginx/HTTPS → Chatwoot web/channel integration → PostgreSQL`

Where asynchronous processing is required, Chatwoot enqueues work in Redis and Sidekiq executes it. The resulting conversation is presented in the agent inbox. The agent's reply follows the reverse channel path.

**Website live chat** enters through the Chatwoot website widget and public application endpoint. The browser experience may also depend on WebSocket/ActionCable connectivity.

**Email** depends on the configured mailbox/provider integration for inbound and outbound mail. It must be validated separately; it is not proven merely because the Rails process is responding.

### 3.3 Data classification and durability

- PostgreSQL is the durable source for Chatwoot's structured business records.
- Redis is operational state/coordination and must not be treated as a substitute for PostgreSQL backups.
- Object storage holds file objects; PostgreSQL may hold the metadata and references. Restoring the database without the referenced objects can leave conversations with inaccessible attachments.
- Application image and runtime configuration must be recoverable independently of customer data.
- Secrets, API tokens, database passwords, encryption keys and object-storage credentials must be backed up through an approved secret-management process, never committed to Git or pasted into operational logs.

## 4. Current recovery baseline — 2026-12-18

### 4.1 Temporary AWS recovery host

| Item | Current value |
|---|---|
| Provider/region | AWS, Mumbai (`ap-south-1`) |
| Instance | `wise-support-chat-recovery-02` |
| Shape | `t3.medium`, 2 vCPU / 4 GiB RAM |
| OS | Ubuntu Server 24.04.5 LTS, x86_64 |
| Public address | `13.232.143.4` (temporary; do not treat as permanent endpoint) |
| Runtime | containerd 2.2.1, direct `ctr` operation |
| Inbound firewall | SSH-only security group; database/cache ports must remain private |

### 4.2 Recovered application and data

| Component | Verified recovery baseline |
|---|---|
| Chatwoot web/worker image | `ghcr.io/wisedoctor/wise-support-chat@sha256:fc11023a6f146ca475bd003a2071d6dc54f0dbaa2d3c868c792e8f1acad3df19` |
| Runtime | Ruby 3.4.4, Rails 7.2.3.1; Sidekiq 7.3.10 observed |
| PostgreSQL | `pgvector/pgvector:pg16`, PostgreSQL 16.15, pgvector 0.8.6 |
| Redis | `redis:7-alpine`, Redis 7.4.11 |
| PostgreSQL database | `chatwoot_production` |
| PostgreSQL role | `chatwoot` |
| Object storage | OCI S3-compatible endpoint, region `ap-hyderabad-1`, bucket `oracle-oci-bucket-chatwoot-wisehealth` |
| Public application hostname | `support.wisehealth.in` |

The exact Chatwoot image was reconstructed from the original OCI containerd content store, transferred to AWS and integrity-checked. Use the immutable digest above for this recovery baseline; do not silently substitute a mutable tag or a different build.

### 4.3 Current runtime state — verified

- PostgreSQL task `pg16-recovery` is running and listens only on `127.0.0.1:5432`.
- PostgreSQL SCRAM authentication over loopback was verified using the existing database credential.
- Redis task `redis-recovery` is running and listens only on `127.0.0.1:6379`.
- Redis responds `PONG`; recovered RDB and AOF files passed validation; AOF is enabled and last write status reported `ok`.
- Chatwoot web task `chatwoot-web-recovery` is running; host-local HTTP GET to `http://127.0.0.1:3000/` returned `200 OK`.
- Sidekiq task `chatwoot-worker-recovery` is running; process inspection showed Sidekiq 7.3.10.
- The recovery-specific environment file is `/etc/wise-chatwoot-recovery.env`, owner `root:root`, mode `0600`. It preserves the original settings while overriding PostgreSQL and Redis hostnames to loopback.
- Original environment file `/etc/wise-chatwoot.env` remains unchanged, owner `root:root`, mode `0600`.
- PostgreSQL and Redis are not exposed on the AWS public/private interfaces.

### 4.4 Not yet proven on the AWS recovery host

- Nginx reverse proxy and trusted HTTPS certificate;
- DNS cutover;
- agent login and real browser workflow;
- inbox, assignment and conversation operations;
- WebSocket/ActionCable behaviour through Nginx;
- OCI Object Storage connectivity and existing attachment retrieval;
- fresh attachment upload/download;
- website live-chat E2E;
- Telegram inbound/outbound E2E;
- email inbound/outbound E2E;
- restart/reboot persistence and automated service recovery;
- backup schedule, restore rehearsal, monitoring and alerting.

**Do not describe the service as fully restored or production-ready until the relevant functional acceptance checks pass.**

## 5. Business continuity principles and recovery objectives

### 5.1 Recovery priorities

Restore in this order:

1. Preserve the original source and all known-good backups.
2. Restore PostgreSQL and verify database integrity/authentication.
3. Restore Redis sufficiently for application queues and coordination.
4. Start the exact compatible Chatwoot web and worker image.
5. Verify local application health.
6. Restore object-storage access and attachment integrity.
7. Restore secure public ingress (Nginx, TLS, DNS).
8. Validate agent workflows and each required customer channel.
9. Enable normal operations only after acceptance checks.

### 5.2 RTO and RPO

Formal business-approved RTO (Recovery Time Objective) and RPO (Recovery Point Objective) have **not yet been agreed**. Do not invent or imply an SLA.

Definitions for approval:

- **RTO:** maximum acceptable time from service disruption to restored business operation.
- **RPO:** maximum acceptable age of recoverable data, expressed as potential data loss.

Proposed planning categories to discuss with the business owner:

| Data/service | Recovery consideration |
|---|---|
| PostgreSQL | RPO depends on frequency and consistency of database backups/WAL strategy |
| Object storage | RPO depends on bucket durability, object versioning/replication and independent backup policy |
| Redis | May be reconstructable in part, but queued jobs and transient state can be lost; define acceptable queue-loss behaviour |
| Application image/config | Pin immutable image digest and version-control non-secret deployment configuration |
| Secrets | Maintain secure, tested recovery access; never rely on a secret existing only on a failed VM |
| DNS/TLS | Keep registrar/DNS access and certificate issuance procedure documented |

### 5.3 Source preservation and chain of custody

- Original OCI source filesystem/volume is a recovery source and must remain read-only unless a separately approved operation requires otherwise.
- Pristine AWS PostgreSQL and Redis copies are preserved separately from their active working copies.
- Perform repair, startup and validation only against designated working copies.
- Record archive hashes, image digests, timestamps, source identifiers and restore outcomes.
- Never run two writable PostgreSQL instances against the same data directory.
- Never run two Redis instances against the same persistence directory.

## 6. Replacement target: OCI Always Free 2 OCPU / 4 GB

The target is an OCI VM that can support the workload within the Always Free eligibility and current capacity constraints. Eligibility, shape availability, region capacity, boot-volume allowance and account-specific limits must be confirmed in OCI Console at provisioning time.

The replacement should be treated as a **new compute host**, not as a reason to rebuild application state manually.

### 6.1 Portability contract

The following should remain stable across AWS and OCI:

- immutable Chatwoot image digest;
- PostgreSQL major version and pgvector extension compatibility;
- Redis major/minor image lineage and persistence compatibility;
- database name and application role;
- Chatwoot secret/configuration values (securely transferred, not regenerated casually);
- OCI Object Storage bucket and endpoint configuration;
- canonical hostname `support.wisehealth.in`;
- channel identities, tokens and webhook ownership (do not change without explicit cutover plan);
- application storage and attachment references.

The following are provider/host-specific and must be parameterised:

- OS image and package bootstrap;
- CPU architecture;
- private/public IP addresses;
- firewall/security-list rules;
- container runtime installation;
- volume/device paths;
- Nginx package/service configuration;
- DNS target;
- TLS issuance/renewal method.

### 6.2 Architecture target

Preferred target topology is a reproducible single-host deployment with:

- Nginx as the only public application ingress on TCP 443 (and TCP 80 only if required for HTTP redirect/ACME);
- Chatwoot web reachable only from local Nginx;
- Sidekiq worker with no public listener;
- PostgreSQL bound to loopback/private application network only;
- Redis bound to loopback/private application network only, protected and not publicly exposed;
- persistent PostgreSQL and Redis data on dedicated paths/volumes;
- OCI Object Storage as the Active Storage object backend;
- system service supervision/restart policy for all required processes.

The current AWS implementation uses containerd directly with host networking and loopback-only database/cache binds. This is a verified recovery arrangement, not yet a provider-neutral deployment automation package.

### 6.3 Standardisation work required before calling this a quick lift-and-shift

Create and test a version-controlled deployment bundle containing:

1. A parameterised Compose specification or equivalent reproducible service definitions.
2. A non-secret environment template with documented variable names and defaults.
3. A secure secret-provisioning procedure (secret values remain outside Git).
4. Persistent volume/path definitions and ownership requirements.
5. Nginx virtual-host template, WebSocket headers and TLS automation instructions.
6. Firewall matrix for OCI VCN/security lists and host firewall.
7. Bootstrap script for the supported OCI OS/runtime.
8. Backup and restore scripts with validation gates.
9. Health checks for web, worker, PostgreSQL, Redis and object storage.
10. A single operator runbook for restore, validation and DNS cutover.

Until this bundle exists and has been rehearsed on a clean replacement VM, the service is **documented for migration but not yet one-command redeployable**.

## 7. Operational recovery runbook

This section is the operator's sequence. It is intentionally expressed as controlled phases with gates; exact commands must be parameterised and tested in the deployment bundle before being treated as a copy/paste production procedure.

### Phase A — declare and prepare

1. Record incident start, affected service and decision owner.
2. Decide whether the source host is unavailable, compromised or merely unreachable.
3. Identify the last known-good PostgreSQL backup, Redis persistence set, object-storage state, immutable app image and secret set.
4. Confirm target CPU architecture matches the image manifest (current recovery image is x86_64/AMD64).
5. Provision replacement OCI VM and confirm capacity, boot volume, networking and SSH access.
6. Keep public ingress closed until application validation is complete.

**Gate:** source data and backup provenance are known; target host is reachable and appropriately secured.

### Phase B — bootstrap replacement host

1. Apply OS updates and install the selected supported container runtime.
2. Configure time synchronisation, hostname, disk mounts and filesystem ownership.
3. Configure firewall/security lists: SSH restricted to authorised administration source; public web ingress only when ready; never open PostgreSQL 5432 or Redis 6379 to the internet.
4. Create persistent data directories for PostgreSQL and Redis.
5. Install Nginx and certificate tooling, but do not cut over DNS yet.
6. Provision secrets from the approved secure source with restrictive permissions.

**Gate:** host is patched, access-controlled, storage mounted and secrets available without exposing them.

### Phase C — restore data

1. Restore PostgreSQL from a consistent backup or preserved working copy using the compatible PostgreSQL 16 + pgvector image.
2. Verify cluster state, system identifier/provenance, database presence, extension availability and expected core table/record checks.
3. Restore Redis persistence files as a coherent set (manifest, base RDB and incremental AOF where applicable).
4. Validate Redis persistence using a disposable copy if a validation tool requires write access.
5. Start PostgreSQL and Redis with private/loopback-only listeners.
6. Verify database authentication and Redis health.
7. Never point a second database process at a directory already in use.

**Gate:** database integrity/authentication and Redis persistence are verified; no database/cache port is public.

### Phase D — restore Chatwoot application

1. Pull/import the exact immutable Chatwoot image digest.
2. Provision the recovery environment from the approved secret set. Override only host-specific connection endpoints; preserve stable application secrets and object-storage configuration.
3. Start the web process with an internal-only listener.
4. Verify local HTTP health and application logs.
5. Start Sidekiq with the same application image and matching environment.
6. Verify worker process and Redis/DB connectivity.
7. Verify Active Storage service selection and object-storage connectivity without deleting or overwriting customer objects.

**Gate:** web responds, worker is running, application can reach database/cache, and object storage can read/write a controlled probe object.

### Phase E — restore public ingress

1. Configure Nginx for `support.wisehealth.in`.
2. Proxy to the local Chatwoot web listener.
3. Preserve forwarded Host, client IP and HTTPS protocol headers.
4. Configure WebSocket upgrade handling for ActionCable.
5. Issue/renew a trusted certificate; do not copy private TLS keys into Git or chat.
6. Validate Nginx configuration and HTTPS locally/against the target host before DNS change.
7. Confirm host and cloud firewall expose only intended ingress.

**Gate:** trusted HTTPS works, WebSocket upgrade works, and database/cache remain private.

### Phase F — functional acceptance and DNS cutover

Perform the acceptance matrix in Section 8 before changing DNS. Lower DNS TTL in advance only if the DNS provider and change window permit it.

1. Confirm support representative can sign in.
2. Confirm correct accounts, inboxes, contacts and historical conversations appear.
3. Confirm a controlled new conversation can be received and answered.
4. Confirm each channel separately.
5. Confirm attachments can be uploaded, retrieved and delivered.
6. Confirm worker jobs complete and no sustained queue backlog/error condition is present.
7. Change DNS to the new public ingress only after acceptance.
8. Recheck public DNS, HTTPS, login and channel paths after propagation.
9. Keep the old host/data intact until the agreed observation period and rollback decision have passed.

**Gate:** business owner accepts the restored support workflow; rollback path remains available.

## 8. Business acceptance checklist

| Capability | Acceptance evidence | Status at 2026-12-18 AWS checkpoint |
|---|---|---|
| Core database | Database reachable; expected Chatwoot records present | Verified |
| Web application | Local Rails endpoint returns HTTP 200 | Verified |
| Background worker | Sidekiq process alive | Process verified; job completion/log review pending |
| Secure public access | Trusted HTTPS at canonical hostname | Pending |
| Agent access | Support representative can log in | Pending |
| Conversation history | Existing conversations and messages visible in UI | DB records verified; UI validation pending |
| Assignment | Inbox assignment and agent availability behave correctly | Pending |
| Website live chat | New visitor message and agent reply | Pending |
| Telegram POC | Inbound/outbound E2E using `@wise_chatwoot_poc_bot` | Pending |
| Existing WISE Telegram support | E2E using `@wescura_support_bot` without bot/webhook mix-up | Pending; do not disturb during recovery |
| Email | Inbound and outbound controlled email | Pending |
| Attachments | Existing and new object retrieval/upload | Pending |
| Reboot recovery | All services return after host reboot | Pending |
| Backup restore | Restore rehearsal from independent backup | Pending |
| Monitoring/alerting | Detect web, worker, DB, Redis, disk and certificate failures | Pending |

## 9. Security and operational controls

- Keep PostgreSQL and Redis inaccessible from public networks.
- Redis must not run with broad interface binding and disabled protected mode on a host network.
- PostgreSQL TCP authentication must use SCRAM; do not rely on loopback `trust` rules for the application network.
- Environment files containing secrets must be root-owned and mode `0600`; never print their contents.
- Rotate credentials that were exposed during recovery diagnostics before public reactivation.
- Preserve the stable Chatwoot `SECRET_KEY_BASE` and other encryption/session-critical configuration when migrating; do not regenerate casually.
- Protect OCI Object Storage credentials and verify their access policy.
- Restrict SSH and administrative access; use key-based access and a documented authorised source range.
- Keep image digests, OS/runtime versions, package versions and configuration changes recorded.
- Configure automated security updates/patch windows and monitor disk space, memory, CPU, service health and TLS expiry.
- Backups must be independent of the VM being protected. A copy on the same boot volume is not a disaster-recovery backup.

## 10. Backup policy to formalise

The following policy decisions remain open for business/technical approval:

| Asset | Required protection | Validation |
|---|---|---|
| PostgreSQL | Scheduled consistent backups; define retention and optional WAL/PITR strategy | Restore to isolated host; run integrity and application checks |
| Redis | Persistence backup or documented rebuild/recovery strategy | Validate RDB/AOF and application queue behaviour |
| OCI Object Storage | Bucket durability, object versioning/retention and independent recovery approach | Retrieve known historical and newly uploaded objects |
| Application image | Immutable digest and retained registry availability | Pull/import image on clean host |
| Runtime configuration | Version-controlled templates, no secrets | Recreate service config from templates |
| Secrets | Secure vault/controlled encrypted escrow and recovery access | Test authorised retrieval and rotation |
| Nginx/DNS/TLS | Version-controlled templates and documented provider access | Rebuild ingress and issue trusted certificate |

A backup is not considered proven until a restore test has been completed and recorded.

## 11. Rollback and migration principles

- Keep the old host running or preserved until the new host passes business acceptance and the agreed observation window.
- Do not run two writable copies of the same PostgreSQL or Redis data.
- Prefer a controlled maintenance window for final database synchronisation and DNS cutover.
- DNS rollback alone does not reverse writes made on the new host. Define how post-cutover writes are handled before rollback.
- If both hosts cannot safely share a single live database/object store, explicitly choose one active writer.
- Keep the canonical hostname stable; move its DNS target, not the customer-facing URL.
- Do not change Telegram webhook ownership as a side effect of a server migration. Verify each bot's webhook before and after any approved endpoint change.
- Preserve the old source and backups until the migration is formally closed.

## 12. Roles, ownership and review

The service owner should approve RTO/RPO, customer-impact tolerances, maintenance windows and the decision to cut over/roll back. The technical operator owns host provisioning, data restoration, runtime configuration, ingress and evidence capture. Support operations should validate agent workflows and channel behaviour.

Review this document after every material infrastructure change, every restore rehearsal and every provider migration. Keep the chronological command-level history in the environment changelog; keep reusable procedures here and in the future deployment bundle.

## 13. Related records

- [Environment change log](./WISE-SUPPORT-DRESS-REHEARSAL-ENVIRONMENT-CHANGELOG-2026-10-02.md) — chronological record of implementation and recovery actions.
- Future deployment bundle — to be created and tested before claiming quick lift-and-shift readiness.
- Pilot/E2E backlog — channel, assignment and attachment functional issues remain tracked separately.

---

**Current conclusion (2026-12-18):** The AWS recovery host has a running Chatwoot application foundation (PostgreSQL, Redis, Rails web and Sidekiq). Local HTTP and database authentication are verified. Public ingress, object storage, browser/agent workflows, channel E2E, backup automation and clean-host redeployment remain outstanding. This is a recovery checkpoint, not a production-readiness sign-off.


---

## 14. AWS recovery ingress checkpoint — 2026-12-18

A public-ingress preparation milestone has been completed on the AWS recovery host:

- Nginx 1.24 is installed, enabled and running under systemd.
- A dedicated `support.wisehealth.in` HTTP virtual host proxies to Chatwoot at `127.0.0.1:3000`.
- WebSocket upgrade handling and forwarded request headers are configured.
- Nginx configuration validation passed.
- A host-local request through Nginx returned Chatwoot's actual application response (`HTTP 200 OK`), including application assets and session cookie.

This proves the local reverse-proxy path only. It does **not** yet prove public reachability, trusted HTTPS, browser login, ActionCable/WebSocket operation, object-storage access, attachment handling or customer-channel E2E.

At this checkpoint:
- Canonical DNS still points to the former OCI address `140.245.237.47`; AWS recovery host public address is `13.232.143.4`.
- AWS security-group ingress remains SSH-only; public TCP 80/443 have not been opened.
- TLS issuance and DNS cutover are deliberately deferred until the AWS ingress configuration is ready.
- PostgreSQL and Redis remain bound to loopback only; never expose TCP 5432 or 6379 publicly.
- No Telegram webhook or bot configuration has been changed.

### Updated recovery gate

The local Nginx-to-Chatwoot proxy test is now **Verified**. The remaining public-ingress gate is: prepare and validate the host configuration, authorise only required web ingress, coordinate DNS, issue a trusted certificate, and validate the canonical hostname over HTTPS before agent/channel acceptance testing.

Do not describe the service as restored for users until trusted HTTPS and the business acceptance checks in Section 8 have passed.


---

## 15. AWS public HTTP ingress — externally verified (2026-12-18)

The AWS recovery instance security group was updated to allow inbound TCP 80 and 443. An external Windows workstation then sent a HEAD request to the AWS public IP with Host header `support.wisehealth.in`.

The response was `HTTP/1.1 200 OK` from Nginx 1.24 and included Chatwoot application response headers, asset preload links and a session cookie. This confirms the Internet-to-AWS-Nginx-to-Chatwoot path over HTTP.

The canonical DNS record has **not** been changed: `support.wisehealth.in` still resolves to the former OCI address `140.245.237.47`; AWS recovery address is `13.232.143.4`.

Recovery gate update:
- AWS public HTTP ingress: **Verified**.
- Nginx reverse proxy to Chatwoot: **Verified**.
- Canonical DNS cutover: **Pending**.
- Trusted HTTPS and browser login: **Pending**.

The HEAD request's `Content-Length: 0` reflects the request method and is not interpreted as a blank page; response headers and the Chatwoot session cookie were present.

Continue to keep PostgreSQL and Redis private on loopback. Public ingress is limited to web ports 80/443. No Telegram webhook or bot identity was changed. This remains an ingress milestone, not full business-service restoration.


---

## 16. DNS authority and safer TLS cutover sequence (2026-12-18)

The operator's external DNS lookup confirmed that `wisehealth.in` is delegated to Vercel DNS (`ns1.vercel-dns.com`, `ns2.vercel-dns.com`). The current `support.wisehealth.in` A record still resolves to the former OCI public address `140.245.237.47`; the AWS recovery host is `13.232.143.4`.

The DNS control plane for the cutover is therefore Vercel DNS.

To avoid directing canonical-hostname users to AWS before HTTPS is ready, the planned sequence is:
1. Obtain a trusted certificate using DNS-01 validation while leaving the current A record unchanged.
2. Configure Nginx TLS on AWS and validate it against the AWS IP using an explicit hostname resolution override.
3. Only after successful HTTPS validation, change the Vercel DNS A record for `support.wisehealth.in` to `13.232.143.4`.
4. Validate DNS propagation, canonical HTTPS, browser login and business workflows.

This is a planned sequence, not yet executed. No DNS record or Telegram webhook was changed at this checkpoint.


## 17. AWS trusted HTTPS ingress verified — 2026-12-18

The AWS recovery host now has a Let's Encrypt certificate for `support.wisehealth.in`, obtained using a manual DNS-01 challenge through Vercel DNS. The certificate and private key are stored at:

- `/etc/letsencrypt/live/support.wisehealth.in/fullchain.pem`
- `/etc/letsencrypt/live/support.wisehealth.in/privkey.pem`

The certificate was reported to expire on 2027-03-18. Certbot explicitly warned that manual DNS certificates are not automatically renewed without an authentication hook; renewal automation/procedure remains an outstanding operational requirement.

Nginx now has an HTTPS virtual host on TCP 443 while retaining HTTP on TCP 80. Configuration validation passed, Nginx reloaded, and an external Windows curl test used `--resolve support.wisehealth.in:443:13.232.143.4` to reach AWS directly while preserving the canonical TLS hostname. The request completed without a Schannel trust/hostname error and returned `HTTP 200 OK` with Chatwoot application headers and a session cookie.

Status interpretation:
- AWS direct HTTPS ingress and reverse proxy: **Verified**.
- Public canonical DNS cutover: **Pending**; the A record still points to OCI `140.245.237.47`, while AWS is `13.232.143.4`.
- Browser sign-in, ActionCable/WebSocket, inbox workflows, object-storage and attachment read/write, Telegram/email E2E, reboot recovery, independent backups and monitoring: **Pending**.
- Telegram bot identities and webhook ownership remain unchanged.

Do not treat the service as restored for users or production-ready until the remaining business acceptance checks in Section 8 pass. Establish certificate renewal before 2027-03-18.


## 18. AWS HTTPS full-page GET response verified — 2026-12-18

An external Windows workstation sent a normal GET request to `https://support.wisehealth.in/` while using curl's `--resolve` option to direct the connection to AWS `13.232.143.4`. Public DNS was therefore bypassed for this test and remained unchanged.

The response was `HTTP/1.1 200 OK`, with `Content-Type: text/html; charset=utf-8`, `Content-Length: 10502`, Chatwoot dashboard asset preload links, a session cookie and Rails request/runtime headers. This confirms that the AWS HTTPS reverse-proxy path served a non-empty Chatwoot HTML response using the trusted canonical hostname.

This does not yet verify interactive browser login, JavaScript asset loading, ActionCable/WebSocket, agent workflows, object storage/attachments or channel E2E. Canonical DNS still points to OCI `140.245.237.47`; DNS cutover remains pending and no Telegram webhook has been changed.


## 19. AWS Chatwoot login page reached in browser — 2026-12-18

Browser validation was performed from the operator's Windows workstation using a temporary local hosts-file entry mapping `support.wisehealth.in` to AWS `13.232.143.4`. After flushing the local DNS resolver cache, Chrome opened `https://support.wisehealth.in` and displayed the Chatwoot login screen without a reported certificate/security warning.

This verifies browser-level access to the AWS Chatwoot login page over the canonical hostname and trusted HTTPS. It does not yet prove successful agent authentication or post-login workflows.

The hosts-file change is local only. Public Vercel DNS remains pointed at OCI `140.245.237.47`; public cutover is pending. No Telegram bot identity or webhook ownership was changed. Continue with controlled agent login and functional acceptance before any DNS change.


## 20. Existing Chatwoot agent login and restored data verified — 2026-12-18

The operator retrieved the existing Chatwoot login identity from the restored database via a read-only Rails query, then successfully signed in to the AWS-recovered Chatwoot portal using the existing credentials. The operator confirmed that the portal opened with the old data intact.

This verifies:
- Existing user identity and account authentication on the AWS recovery host.
- Successful browser login over the trusted HTTPS endpoint.
- Restored application/database state is accessible through the Chatwoot UI, with historical data reported intact by the operator.

This is a strong business-acceptance milestone, not a complete restoration sign-off. Continue validating inboxes, conversation/message history, assignment and live updates, website live chat, attachments/object storage, and each messaging channel. Public DNS remains on OCI `140.245.237.47`; the AWS test used a local Windows hosts-file override to `13.232.143.4`. Keep the override in place through remaining AWS validation. No Telegram bot or webhook configuration was changed.


## 21. Restored inbox inventory confirmed — 2026-12-18

The operator confirmed that the AWS-recovered Chatwoot UI shows all three pre-existing inboxes and their prior information:
- `WISE Health Email Support` — Email (`wisehealth.ops@gmail.com`).
- `WISE Health™ Support` — Website (`https://wisehealth.in`).
- `Wise_chatwoot_poc_bot` — Telegram (`@wise_chatwoot_poc_bot`).

The website inbox may be reused for the dedicated `wisehealth.in/support` page's patient and partner chat experiences if a shared queue is intended. Capture the visitor's persona/source (for example, patient vs partner) in pre-chat fields or conversation attributes. If distinct routing, permissions, SLAs or reporting are required, assess separate website inboxes. Do not assume a shared inbox provides tenant or persona isolation.

The Telegram inbox shown is the rehearsal bot `@wise_chatwoot_poc_bot`; it is not the separate existing WISE Support bot `@wescura_support_bot`. Keep both identities and webhook ownership separate.

The screenshot/UI inventory verifies that inbox configuration is visible after restoration; individual channel operation, widget behaviour, email delivery, Telegram E2E, attachments/object storage and live updates remain to be tested. DNS cutover remains pending.


## 22. Website inbox settings inspected — 2026-12-18

The restored `WISE Health™ Support` website inbox was inspected in the AWS Chatwoot UI. Its existing configuration shows:
- Website domain `https://wisehealth.in`; widget colour `#3EDB3F`.
- File picker, emoji picker and end-conversation control enabled.
- Channel greeting enabled; email collection and conversation continuity via email enabled.
- Messages after resolution enabled.
- Identity validation requirement disabled.
- Allowed Domains blank; the UI explicitly indicates that blank permits all domains and is not recommended for production.
- The operator's agent presence is displayed as available.

No settings were modified. Before rollout, restrict Allowed Domains to the exact approved embedding hostnames (including any patient/partner subdomains actually used). Do not enable identity validation until a trusted backend integration securely signs user identity tokens; the inbox secret must never be exposed to browser JavaScript. File-picker availability does not prove attachment storage or delivery; those remain acceptance tests. The visible available-agent state does not yet prove ActionCable presence or live assignment behaviour.


## 23. Website widget domain restriction and pre-chat form reviewed — 2026-12-18

The operator reports that the Website Inbox Allowed Domains setting has now been restricted to `wisehealth.in` (operator-confirmed; the latest screenshot shows the Pre Chat Form tab, not the saved Allowed Domains value).

The Pre Chat Form is enabled. Its prompt is "Share your queries or comments here." The available standard fields are emailAddress (email), fullName (text) and phoneNumber (text). In the screenshot, the toggles appear off for all three fields; the email Required checkbox appears checked while the field toggle appears off. Confirm the actual widget preview before relying on collection of these values. No changes were made.

The standard fields do not provide a patient-versus-partner selector. For a shared inbox, distinguish source/persona using supported Chatwoot widget custom attributes or page-specific widget configuration and verify the resulting conversation metadata. Confirm exact patient and partner page hostnames: an apex-domain allow-list entry may not cover separate subdomains automatically. The public website token is suitable for browser embedding; the identity-validation secret is not.

## 24. Widget preview limitation and patient-portal workstream boundary — 2026-12-18

The Chatwoot inbox Settings-page Preview was confirmed by the operator to be a static/mock preview; its "Start Conversation" control does not initiate an interactive conversation. It is not end-to-end widget evidence. A real SDK embed on an allowed first-party page is required for functional widget testing.

The operator has asked to stop low-level Chatwoot widget configuration investigation for now and document the findings. Do not continue modifying inbox settings as part of the current task.

The active product work returns to the WISE Health patient portal. The core portal owns patient-facing navigation and the Help & Support journey; Chatwoot remains a support provider/backend integration, not the patient-facing product identity. Keep only the planned support placeholder/hook until the patient-portal journey is ready for the separately sequenced live widget integration. The public Help & Support route is `/support`, distinct from the staff Chatwoot portal hostname `support.wisehealth.in`.
