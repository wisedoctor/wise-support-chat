# WISE Support — Dress Rehearsal Environment Change Log

**Purpose:** Historical, implementation-specific record of the environment changes made to establish and rehearse the hosted WISE Support + Chatwoot + Telegram integration.

**Scope:** OCI hosted dress rehearsal, supporting GHCR image selection, abandoned Render validation, Chatwoot runtime bootstrap, public HTTPS validation, Telegram webhook/channel configuration, and operational test configuration.

**Status:** Dress rehearsal / pilot-prep environment. Not a production hardening record.

**Updated:** 2026-10-02  
**Latest checkpoint:** WISE Health Website Support Inbox configured; native `/support` integration next

---

## 1. Why this document exists

The main environment reference records the current infrastructure state and long-term environment principles.

This companion document records the **sequence of changes actually made during the dress rehearsal**, including temporary validation changes and diagnostic configuration. It is intended to answer:

- What did we change?
- Why did we change it?
- What was temporary vs persistent?
- What was proven?
- What should be retained, hardened, or removed before production?

It deliberately sits separately from the environment setup reference and from the pilot/E2E backlog.

---

# 2. Starting point

The WISE Support implementation began with:

- Chatwoot v4.14.2 running locally;
- Telegram → Chatwoot → Support Rep proven locally;
- Chatwoot → Telegram reverse reply proven locally;
- a development-only ngrok/proxy ingress;
- WISE backend/frontend running separately;
- a requirement to prove the same architecture on a remotely hosted environment.

The local environment was not treated as the production topology.

The objective of the hosted dress rehearsal was to prove:

```
Patient Telegram
      ↓
public HTTPS
      ↓
Chatwoot
      ↓
Sidekiq
      ↓
Support Inbox
      ↓
Support Rep
      ↓
Telegram
      ↓
Patient
```

before proceeding into pilot operations, RBAC and production entry-point work.

---

# 3. Render validation attempt — subsequently archived

## 3.1 Initial Render direction

The first hosted validation direction used Render:

- Render Web Service;
- Render Background Worker;
- Render PostgreSQL 16;
- Render Key Value / Redis-compatible service;
- GHCR image-backed deployment;
- OCI Object Storage as S3-compatible attachment storage.

A Render source-build attempt was made first.

### Result

The large Chatwoot source build exhausted the available build memory.

The source-build path was therefore abandoned in favour of a prebuilt GHCR image.

---

## 3.2 Image-backed Render attempt

A GHCR image-backed Render service was then attempted.

A fresh Chatwoot database exposed initialization requirements that were not cleanly handled by the available Render process model:

- fresh database did not yet have Chatwoot initialization state;
- `installation_configs` was absent during first boot;
- Render command/process configuration did not provide a sufficiently clean, repeatable migration/release separation for this validation;
- the resulting deployment path was not considered a reliable hosted rehearsal.

Render was therefore paused/archived as the active hosted validation runtime.

### Decision

Use a directly controllable OCI Compute VM for the dress rehearsal.

Render resources/configuration remain historical/reference infrastructure until explicitly decommissioned.

---

# 4. GHCR image architecture correction

The OCI VM ultimately selected was x86_64/AMD64.

An earlier GitHub Actions build had produced an ARM64 image for the develop branch after a multi-architecture build attempt proved impractical for the rehearsal.

The rehearsal therefore deliberately selected the verified AMD64 build:

```
ghcr.io/wisedoctor/wise-support-chat:sha-a6b2176
```

Verified:

- GitHub Actions runner: x64;
- Build platform: linux/amd64;
- OCI host: linux/amd64;
- image digest:
  `sha256:94260b80fcf4f72fab0f1fc91b7ec7ce1a767f3e44af10077b19d9845828544a`.

The exact image was pulled successfully on OCI and smoke-tested:

```
IMAGE_SMOKE_OK
x86_64
Ruby 3.4.4
Rails 7.2.3.1
```

### Important operational rule

Do not use the current `develop` GHCR tag blindly for an x86_64 OCI deployment if it points to the later ARM64 build.

The rehearsal uses the immutable AMD64 SHA tag above.

---

# 5. OCI Compute environment created

A successful OCI Intel instance was provisioned after several unsuccessful Always Free A1 capacity attempts.

Instance:

- Name: `wise-support-chat-oci-validation`
- Shape: `VM.Standard3.Flex`
- 1 OCPU / 16 GB RAM
- Linux exposes 2 logical CPUs
- Oracle Linux Server 9.8
- x86_64
- public IP: `140.245.237.47`
- user: `opc`

The A1/ARM capacity attempts are historical and were not used for the rehearsal.

---

# 6. OCI networking

The following networking resources were created and retained:

### VCN

`wise-support-chat-vcn`

CIDR:

`10.0.0.0/16`

### Public subnet

`wise-support-chat-public-subnet`

CIDR:

`10.0.0.0/24`

Regional public subnet.

### Internet gateway

`wise-support-chat-igw`

### Route

```
0.0.0.0/0 → Internet Gateway
```

IPv6 was not enabled.

### Security list

TCP 443 from `0.0.0.0/0` was opened for the hosted HTTPS dress rehearsal.

This is a **validation configuration** and must be reviewed/hardened before production.

The OCI networking resources were not recreated during later steps; subsequent work used the existing network.

---

# 7. Docker runtime installed on OCI

Oracle Linux did not provide the required Docker Engine package directly from the initial repositories.

The official Docker CentOS repository was added:

```
https://download.docker.com/linux/centos/docker-ce.repo
```

Docker was installed and enabled.

Verified runtime:

- Docker Engine 29.8.1
- containerd 2.3.6
- Buildx 0.37.1
- Compose plugin 5.5.1

The `opc` user was added to the Docker group and the SSH session was re-established so Docker could be used without sudo.

---

# 8. GHCR authentication

The GHCR package was private even though the GitHub repository was public.

A GitHub Personal Access Token with package-read permission was created and used to authenticate the OCI Docker client.

The credential was deliberately not stored in Git or this document.

The exact AMD64 Chatwoot image was then pulled successfully.

---

# 9. Initial PostgreSQL + Redis dependency setup

The initial dependency images were:

- `postgres:16-alpine`
- `redis:7-alpine`

Named Docker volumes were created:

- `wise-support-postgres-data`
- `wise-support-redis-data`

The dependency containers were initially bound only to localhost:

- PostgreSQL: `127.0.0.1:5432`
- Redis: `127.0.0.1:6379`

This prevented direct public exposure of the database/cache ports.

---

# 10. Private Docker network created

Created:

```
wise-support-net
```

Network ID:

```
d5b39d3d75b17f95456ef724e515ffe23e35b7c9cd2af7fe48e14aca95a32269
```

PostgreSQL and Redis were attached to this network.

Chatwoot was subsequently connected to the same private network.

The intended topology became:

```
             wise-support-net
       ┌──────────┬───────────┐
       │          │           │
   Chatwoot    PostgreSQL    Redis
       │
   Sidekiq
```

Dependency ports remained host-local rather than public.

---

# 11. PostgreSQL readiness and first migration failure
PostgreSQL initially became healthy and accepted connections.

The exact Chatwoot image successfully reached PostgreSQL through the private Docker network.

Chatwoot database preparation was then attempted.

The first meaningful environment failure was PostgreSQL extension compatibility.

The generic PostgreSQL 16 Alpine image did not contain:

```
vector.control
```

The Chatwoot migration path required the pgvector extension.

This was an **environment dependency discovery**, not a Chatwoot application-code defect.

---

# 12. PostgreSQL replaced with pgvector image

The existing PostgreSQL data volume was preserved.

The PostgreSQL container was replaced with:

```
pgvector/pgvector:pg16
```

Verified image digest:

```
sha256:ccc6e83d6e35e931dc7c5def2022729d5a6c370318d099181995567ff1fb4d6b
```

The same persistent PostgreSQL volume was reused.

Extensions were verified, including:

- pg_stat_statements
- pg_trgm
- pgcrypto
- plpgsql
- vector

The exact Chatwoot image was then able to complete:

```
bundle exec rails db:chatwoot_prepare
```

---

# 13. Chatwoot database initialization

A stable `SECRET_KEY_BASE` was generated for the hosted validation environment.

It is not recorded here.

Chatwoot database preparation was rerun successfully.

The resulting database showed:

- `installation_configs` present;
- 107 public tables observed;
- complete Chatwoot migration status;
- all migrations `up`.

The final observed migration was:

```
20260924000000 Add icon to conversation monitors
```

The exact pinned Chatwoot image therefore has a successfully initialized database on the OCI PostgreSQL/pgvector runtime.

---

# 14. Redis runtime

Redis was configured as a persistent AOF-backed container.

Container:

```
wise-support-redis
```

Image:

```
redis:7-alpine
```

Volume:

```
wise-support-redis-data
```

Host binding:

```
127.0.0.1:6379
```

Connectivity was verified independently with:

```
PONG
```

The exact Chatwoot image also successfully reached Redis over the private Docker network.

---

# 15. Persistent Chatwoot Web container

Created:

```
wise-support-chat-web
```

Using:

```
ghcr.io/wisedoctor/wise-support-chat:sha-a6b2176
```

Configured to use:

- PostgreSQL via private Docker DNS;
- Redis via private Docker DNS;
- production Rails environment;
- stable validation `SECRET_KEY_BASE`.

Puma started successfully.

Verified:

- Ruby 3.4.4;
- Rails 7.2.3.1;
- Puma 7.2.1;
- x86_64;
- listening on `0.0.0.0:3000`.

Host-local access initially returned:

```
302 Found
→ /installation/onboarding
```

The Chatwoot onboarding UI was then accessed through an SSH tunnel from the development machine because local port 3000 was already occupied.

SSH tunnel used:

```
-L 3001:127.0.0.1:3000
```

Browser:

```
http://localhost:3001
```

---

# 16. Chatwoot account and initial user

The Chatwoot installation was completed through the browser.

The resulting application account was:

- Account 1

A support user was created:

- Sreedhar Byreeka
- Account 1
- SuperAdmin during validation
- account_user ID 1
- user ID 1

The initial dashboard showed:

- My Inbox;
- no channel/inbox before Telegram onboarding.

This was the starting point for the support-rep rehearsal.

---

# 17. Persistent Sidekiq worker created

Created:

```
wise-support-chat-worker
```

Using the same pinned Chatwoot image.

Command:

```
bundle exec sidekiq -C config/sidekiq.yml
```

No public host port was exposed.

The worker successfully processed scheduled/background jobs.

This was essential because Telegram inbound processing is asynchronous.

The final hosted logical topology became:

```
Internet
   ↓
Nginx :443
   ↓
Chatwoot Web :3000
   ↓
Redis / PostgreSQL
   ↑
Sidekiq Worker
```

---

# 18. Current hosted container set

The final rehearsal container set was:

| Container | Role |
|---|---|
| wise-support-chat-web | Chatwoot Rails/Puma |
| wise-support-chat-worker | Sidekiq |
| wise-support-postgres | PostgreSQL + pgvector |
| wise-support-redis | Redis |

Private Docker network IPs observed:

- PostgreSQL: .2
- Redis: .3
- Web: .4
- Worker: .5

All four were attached to `wise-support-net`.

---

# 19. Public HTTPS validation added

The hosted Chatwoot application initially had no public HTTPS entry point.

Nginx 1.20.1 was installed on the OCI VM.

A temporary self-signed TLS certificate was generated for:

```
140.245.237.47
```

Certificate/key locations:

```
/etc/nginx/ssl/chatwoot-ip.crt
/etc/nginx/ssl/chatwoot-ip.key
```

The private key must never be copied into Git or documentation.

The certificate was configured with the IP address as SAN/CN for validation.

---

# 20. Nginx reverse proxy added

Nginx was configured to:

```
listen 443 ssl
```

and proxy:

```
https://140.245.237.47/
        ↓
http://127.0.0.1:3000
```

Forwarded headers include:

- Host- X-Real-IP
- X-Forwarded-For
- X-Forwarded-Proto

WebSocket upgrade headers were also configured for Chatwoot ActionCable.

Nginx configuration test passed.

Nginx was enabled to start with the VM.

---

# 21. SELinux adjustment for Nginx

The first Nginx HTTPS request returned 502 even though Chatwoot itself was healthy.

The cause was SELinux blocking Nginx from making the upstream connection.

The boolean:

```
httpd_can_network_connect
```

was enabled persistently:

```
sudo setsebool -P httpd_can_network_connect 1
```

After this change:

```
curl -k -I https://140.245.237.47/
```

returned HTTP 200.

This was an environment-level fix and should be retained in the hosted VM configuration if this Nginx/SELinux topology remains.

---

# 22. HTTPS ingress firewall changes

For Telegram/Chatwoot dress rehearsal:

- OCI Security List TCP 443 was opened to `0.0.0.0/0`;
- VM firewalld HTTPS service was enabled.

Ports 5432 and 6379 remained non-public/localhost-bound.

The HTTPS opening is currently a validation configuration and must be reviewed for production.

---

# 23. Public webhook endpoint validation

The public Chatwoot webhook endpoint was tested directly:

```
POST https://140.245.237.47/webhooks/telegram/test
```

The endpoint returned HTTP 200.

This established the public route:

```
Internet
   ↓
OCI TCP 443
   ↓
Nginx
   ↓
Chatwoot :3000
```

before changing the Telegram webhook.

---

# 24. Telegram POC webhook ownership changed

The POC bot:

```
@wise_chatwoot_poc_bot
```

was previously pointed at the older WISE public path.

Telegram `getWebhookInfo` showed:

- old webhook URL;
- pending updates;
- HTTP 404 responses from the old path.

The webhook was then changed to the OCI Chatwoot path:

```
https://140.245.237.47/webhooks/telegram/<bot-token>
```

using the temporary self-signed certificate.

Telegram then reported:

- `has_custom_certificate: true`
- `pending_update_count: 0`
- `ip_address: 140.245.237.47`

This proved Telegram accepted the IP-based HTTPS webhook with the supplied certificate.

### Important

Telegram permits only one active webhook per bot.

Therefore the webhook ownership must always be checked before testing:

```
getWebhookInfo
→ test/change
→ getWebhookInfo
```

Do not point the POC bot at the existing WISE Support bot's webhook.

---

# 25. Chatwoot Telegram Inbox created

The Telegram POC channel was configured in Chatwoot.

Inbox:

```
wise_chatwoot_poc_bot
```

Associated Telegram identity:

```
@wise_chatwoot_poc_bot
```

The Chatwoot UI flow used:

```
Choose Channel
→ Create Inbox
→ Add Agents
→ Ready
```

The support user was added as an inbox collaborator.

---

# 26. Chatwoot inbox settings inspected

The following settings were inspected during the rehearsal:

### Conversation Routing

Configured:

```
Create new conversations
```

### Greeting

Off during the initial test.

### Business availability

Off.

### Collaborators

Support user present.

Automatic conversation assignment was enabled.

Default assignment policy was observed:

- earliest-created conversations first;
- round-robin distribution.

The custom-policy feature was shown as a Business-plan capability and was not used.

No unnecessary configuration changes were made during the initial inspection.

---

# 27. Telegram → OCI → Chatwoot E2E proof

A Telegram test message from the test patient account successfully traversed:

```
Telegram
   ↓
OCI public HTTPS
   ↓
Nginx
   ↓
Chatwoot Telegram webhook
   ↓
Sidekiq
   ↓
Contact
   ↓
Conversation
   ↓
Message
```

Worker logs showed:

- TelegramEventsJob performed;
- contact creation/identification;
- conversation creation;
- message creation;
- assignment job;
- SendReplyJob activity.

This established that the complete hosted inbound path was working.

---

# 28. Chatwoot → Telegram reverse E2E proof

A support representative replied from the Chatwoot Inbox.

The reply was successfully delivered to the patient's Telegram chat.

This established the hosted two-way text baseline:

```
Patient
  ↕
Telegram
  ↕
Chatwoot
  ↕
Support Rep
```

This is the core communication path now considered proven.

---

# 29. Auto-assignment investigation changes / diagnostics

Assignment initially appeared inconsistent.

A conversation could arrive under:

```
Unassigned
```

despite:

- support user being an inbox member;
- automatic assignment enabled;
- green/online-looking UI state.

The investigation inspected:

- `users`;
- `account_users`;
- `inbox_members`;
- `inboxes`;
- assignment policy;
- `AutoAssignment::AssignmentService`;
- `AutoAssignment::AssignmentJob`;
- `AutoAssignment::RoundRobinSelector`;
- `AutoAssignment::InboxRoundRobinService`;
- `AutoAssignment::RateLimiter`;
- `InboxAgentAvailability`;
- `OnlineStatusTracker`;
- browser ActionCable presence.

No manual assignment script was used to create the successful assignment.

The successful assignment observed later:

> Assigned to Sreedhar Byreeka by Default Policy

was generated by Chatwoot's own automatic assignment path.

The browser's ActionCable connection was confirmed to be sending presence updates every 20 seconds.

Redis showed current user presence and online status.

This investigation should remain recorded as pilot/E2E evidence rather than environment setup.

---
# 30. New Android patient-context rehearsal

A separate Android device was used to test the new CTA as a genuinely new patient context.

Telegram conversation:

```
/start
Need medicines for my son
```

Support replied:

```
do you have Rx?
```

Chatwoot showed:

- new contact: Durga;
- new conversation #2;
- Telegram POC inbox;
- initially Unassigned.

This is a valuable pilot scenario because it validates:

```
new user
  ↓
medicine intent
  ↓
Support
```

The assignment behaviour remains an open pilot-prep item until a clean new-conversation assignment test is completed.

---

# 31. Attachment/media validation attempted

The text-only path is proven.

Attachment testing exposed failures:

### Outbound .txt

A simple .txt attachment sent from Chatwoot:

- was shown as failed/red;
- did not reach the Telegram patient.

### Outbound Rx image

A prescription-sheet image/photo:

- was shown as failed/red;
- did not reach the Telegram patient.

These are **not yet solved**.

They have therefore been classified as pilot blockers in:

```
docs/WISE-SUPPORT-PILOT-PREP-BACKLOG.md
```

The current environment change log records the fact that attachment validation was attempted; diagnosis belongs in the pilot/E2E workstream.

---

# 32. Chatwoot welcome-message capability inspected

The Telegram Inbox exposes a configurable welcome/onboarding capability.

This was identified as important beyond the current rehearsal:

- welcome text can establish expectations;
- it can guide first-contact context;
- it may help reduce repeated questions;
- it provides a current Chatwoot implementation of a future provider-neutral Support capability.

No broad architecture dependency on Chatwoot welcome configuration was introduced.

The eventual WISE Support abstraction should preserve the capability even if Chatwoot is replaced.

---

# 33. Telegram /start observation

The new Android rehearsal confirmed that the Telegram first-contact experience currently exposes:

```
/start
```

This is now an explicit pilot UX investigation item.

Open questions:

- can the user-facing action be avoided?
- can it be made less technical?
- can the holding-page CTA explain it?
- can the welcome message provide friendlier guidance?
- can the word "bot" be de-emphasized?

No production UX change has yet been made as a result.

---

# 34. What has been proven by the dress rehearsal

### Proven

- OCI x86_64 host can run the exact pinned Chatwoot image.
- PostgreSQL/pgvector runtime can initialize Chatwoot.
- Redis works as the Chatwoot queue/cache dependency.
- Chatwoot Web starts successfully.
- Chatwoot Sidekiq worker starts successfully.
- Nginx can expose Chatwoot through HTTPS.
- A stable DNS hostname now resolves to the OCI Chatwoot ingress.
- Let's Encrypt trusted TLS is active for `support.wisehealth.in`.
- Chatwoot portal is reachable through `https://support.wisehealth.in` for support-rep access.
- Telegram POC webhook has been migrated from the temporary IP endpoint to `https://support.wisehealth.in/webhooks/telegram/<bot-token>`.
- Telegram reports `has_custom_certificate: false` on the hostname webhook, as expected with publicly trusted TLS.
- Telegram reports `pending_update_count: 0` after migration.
- Telegram inbound text reaches Chatwoot through the stable hostname.
- Chatwoot creates/continues conversations.
- Support Rep can service the conversation through the hostname-based portal.
- Chatwoot outbound text reaches Telegram through the stable hostname path.
- The two-way text E2E was rerun successfully after the hostname migration.
- New patient context can enter the support conversation.
- Chatwoot welcome-message capability exists.
- Auto-assignment path has been exercised and observed assigning a conversation through Default Policy.

### Not yet proven / not production-ready

- reliable attachment/media delivery;
- final attachment storage configuration;
- production Telegram bot identity;
- production webhook;
- production secrets management;
- production backup/restore;
- production monitoring/log retention/alerting;
- final OCI firewall hardening;
- boot/restart/recovery rehearsal;
- object-storage E2E;
- final RBAC;
- formal Support → WISE operational hand-off;
- context-aware production entry-point routing.

---

# 35. Temporary dress-rehearsal changes that must not silently become production assumptions

The following are deliberately temporary or validation-specific:

| Change | Status |
|---|---|
| Public OCI IP as infrastructure address | Validation-environment value; not a patient-facing URL |
| Self-signed IP TLS certificate | Historical validation-only; trusted hostname TLS is now active |
| TCP 443 open broadly | Validation-only; harden for production |
| Telegram POC bot | Dress rehearsal only |
| POC bot webhook on OCI IP | Replaced by stable hostname webhook |
| GHCR SHA image selected for x86_64 | Retain immutable-image principle; production image decision later |
| SuperAdmin validation user | Rework under RBAC |
| Chatwoot local/default assignment policy | Pilot configuration; final policy to be established |
| Welcome message configuration | Rehearsal capability; final copy/process TBD |
| Current public OCI IP | May change |
| Direct IP browser access with certificate warning | Historical validation-only |

---

# 37. WISE Health Website Support Inbox created

A second Chatwoot channel has now been configured for the next native WISE Health web-support slice.

Configured Website Inbox:

- **Inbox name:** `WISE Health™ Support`
- **Website domain:** `https://wisehealth.in`
- **Welcome heading:** `WISE Health™ Support`
- **Welcome message:** configured for WISE Health care/support context
- **Sender mode:** Friendly
- **Sender identity:** WISE Health
- **Collaborators:** configured
- **Widget preview:** verified in Chatwoot
- **Launcher:** enabled/configured
- **Conversation/greeting settings:** configured for the pilot

The Chatwoot Website Inbox has generated its own website token and installation script.

### Credential handling

The website token is a secret and is **not recorded in this document, Git, screenshots, or chat context**.

The generated Chatwoot script is treated as provider-specific implementation detail. The token should be supplied only through the appropriate runtime/environment configuration when the web integration is implemented.

### Architecture boundary

The native WISE Health `/support` page belongs to the core `quick-chat-landing` application.

The Chatwoot-specific Website Inbox configuration and provider implementation remain owned by:

`wisedoctor/wise-support-chat`

The core application should not absorb a broad Chatwoot integration or duplicate Chatwoot configuration.

### Current status

The Website Inbox configuration is complete enough to begin the **native WISE Health `/support` integration**.

What is **not yet proven**:

- `wisehealth.in/support` native page;
- browser → Chatwoot Website Inbox;
- web conversation → configured Support Rep;
- Support Rep → browser reply;
- conversation persistence/re-entry;
- assignment behaviour for Website conversations.

These become the next web-support validation slice.

---

# 36. Environment state at the end of dress rehearsal

The hosted rehearsal currently represents:

```
Patient Telegram
      ↓
@wise_chatwoot_poc_bot
      ↓
https://support.wisehealth.in
      ↓
OCI Security List / firewalld
      ↓
Nginx trusted TLS termination
      ↓
Chatwoot Web :3000
      ↓
Chatwoot Telegram Channel
      ↓
Sidekiq
      ↓
PostgreSQL + pgvector / Redis
      ↓
Support Inbox
      ↓
Support Rep via https://support.wisehealth.in
      ↓
Telegram patient
```

The stable hostname is now the operational public ingress for the rehearsal.

The Chatwoot support-rep portal is also available at:

```
https://support.wisehealth.in
```

The Telegram POC webhook is:

```
https://support.wisehealth.in/webhooks/telegram/<bot-token>
```

Telegram verification after migration:

- `has_custom_certificate: false`;
- `pending_update_count: 0`;
- IP address: `140.245.237.47`.

The two-way text E2E was rerun after this migration and passed.

This is still **not the final production topology**. The hostname is stable for the validation environment, while the underlying OCI IP may change.

---

# 37. Relationship to other documents

Use this document when asking:

> What changes did we actually make to establish the hosted dress rehearsal?

Use:

- `WISE-SUPPORT-ENVIRONMENT-REFERENCE.md` for the current environment/infrastructure reference and architectural environment decisions.
- `WISE-SUPPORT-STABLE-HTTPS-INGRESS-AND-TLS-RUNBOOK-2026-10-02.md` for the stable hostname, certificate issuance/renewal and Nginx TLS procedure.
- `WISE-SUPPORT-PILOT-PREP-BACKLOG.md` for open pilot work and sequencing.
- `WISE-SUPPORT-PILOT-PREP-HANDOVER-2026-10-02.md` for new-session context and continuation instructions.
- `WISE_SUPPORT_CURRENT_ENVIRONMENT_AND_MAINTENANCE_RUNBOOK.md` for local/development diagnostics and maintenance.
- `WISE-SUPPORT-CHATWOOT-TELEGRAM-FALLBACK-ARCHITECTURE.md` for the deferred fallback/restore architecture.

---

# 38. Final transition rule

The dress rehearsal has served its purpose:

**prove the support communication technology and expose the operational gaps.**

The next work should therefore move toward:

```
Pilot-prep closure
       ↓
RBAC
       ↓
Initial Support → WISE hand-off
       ↓
Production entry-point audit/design
       ↓
Controlled production migration
```

Do not continue changing the rehearsal environment merely for experimentation once a pilot-prep item has enough evidence to proceed to the next milestone.
 Temporary dress-rehearsal changes that must not silently become production assumptions

The following are deliberately temporary or validation-specific:

| Change | Status |
|---|---|
| Public OCI IP as Chatwoot endpoint | Validation-only |
| Self-signed IP TLS certificate | Validation-only |
| TCP 443 open broadly | Validation-only; harden for production |
| Telegram POC bot | Dress rehearsal only |
| POC bot webhook on OCI IP | Dress rehearsal only |
| GHCR SHA image selected for x86_64 | Retain immutable-image principle; production image decision later |
| SuperAdmin validation user | Rework under RBAC |
| Chatwoot local/default assignment policy | Pilot configuration; final policy to be established |
| Welcome message configuration | Rehearsal capability; final copy/process TBD |
| Current public OCI IP | May change |
| Direct IP browser access with certificate warning | Validation-only |

---

# 36. Environment state at the end of dress rehearsal

The hosted rehearsal currently represents:

```
Patient Telegram
      ↓
@wise_chatwoot_poc_bot
      ↓
https://140.245.237.47
      ↓
OCI Security List / firewalld
      ↓
Nginx TLS termination
      ↓
Chatwoot Web :3000
      ↓
Chatwoot Telegram Channel
      ↓
Sidekiq
      ↓
PostgreSQL + pgvector / Redis
      ↓
Support Inbox
      ↓
Support Rep
      ↓
Telegram patient
```

This is the **current proven hosted dress-rehearsal path**.

It is not the final production topology.

---

# 37. Relationship to other documents

Use this document when asking:

> What changes did we actually make to establish the hosted dress rehearsal?

Use:

- `WISE-SUPPORT-ENVIRONMENT-REFERENCE.md` for the current environment/infrastructure reference and architectural environment decisions.
- `WISE-SUPPORT-PILOT-PREP-BACKLOG.md` for open pilot work and sequencing.
- `WISE-SUPPORT-PILOT-PREP-HANDOVER-2026-10-02.md` for new-session context and continuation instructions.
- `WISE_SUPPORT_CURRENT_ENVIRONMENT_AND_MAINTENANCE_RUNBOOK.md` for local/development diagnostics and maintenance.
- `WISE-SUPPORT-CHATWOOT-TELEGRAM-FALLBACK-ARCHITECTURE.md` for the deferred fallback/restore architecture.

---

# 38. Final transition rule

The dress rehearsal has served its purpose:

**prove the support communication technology and expose the operational gaps.**

The next work should therefore move toward:

```
Pilot-prep closure
       ↓
RBAC
       ↓
Initial Support → WISE hand-off
       ↓
Production entry-point audit/design
       ↓
Controlled production migration
```

Do not continue changing the rehearsal environment merely for experimentation once a pilot-prep item has enough evidence to proceed to the next milestone.


---

# 39. Active Storage / attachment infrastructure diagnosis — 2026-10-02

The attachment/media investigation was extended before making any storage or container changes.

## Current Docker storage configuration

The following inspection commands were run against the live rehearsal containers:

```
docker inspect wise-support-chat-web --format '{{json .Mounts}}'
→ []

docker inspect wise-support-chat-worker --format '{{json .Mounts}}'
→ []
```

Therefore neither Chatwoot Web nor Sidekiq Worker currently has a Docker volume/bind mount attached to its container configuration.

## Current WEB filesystem

`/app/storage` currently contains exactly three files:

```
/app/storage/bd/2m/bd2m557vhad2hqf22bqf14vspp4o
/app/storage/ro/o8/roo8jmr0z2bk9q47yqx30bgjbghs
/app/storage/59/8k/598kn56ozb7skhrsu5dm7r7p9m71
```

Each is:

- 8 bytes;
- ASCII text;
- no line terminator;
- owned by root;
- identical SHA-256:
  `1d5f671fbc083af9a0ac801f24b93569fc6f9702af3fceee0ea7ca1a0018f001`.

The timestamps and blob keys correspond to the three recent `patient_guidance_test_doc.txt` test uploads.

The WORKER filesystem has no corresponding Active Storage files.

## Database/filesystem mismatch observed

PostgreSQL contains additional Active Storage blob metadata for older attachments, while the current WEB filesystem does not contain all of those referenced objects.

The Rails logs already demonstrated an `ActiveStorage::FileNotFoundError` while attempting to read a DB-referenced blob/representation.

Separately, the logs showed successful Active Storage redirect handling for at least one `file_1.jpg` request, so the evidence is not that all attachment storage is broken. The current state is **partial/incomplete filesystem availability**.

## Operational conclusion

Two distinct infrastructure facts are now established:

1. **WEB and WORKER do not share Active Storage storage.**
2. **WEB's current local Active Storage filesystem is incomplete relative to PostgreSQL blob metadata.**

Therefore the next storage change must not simply mount a new empty shared volume over `/app/storage`.

The safe sequence is:

```
preserve/correlate existing files
        ↓
establish persistent shared Active Storage backend
        ↓
mount identically into WEB + WORKER
        ↓
verify existing and new attachment reads
        ↓
rerun Telegram media E2E
```

No storage volume replacement, container recreation, or destructive cleanup was performed during this diagnostic step.

Attachment/media remains an open pilot-prep item.

---

# 40. E2E smoke-test checkpoint — 2026-10-02

The stable-hostname migration and subsequent validation are now part of the rehearsal smoke-test evidence.

### Proven

- `support.wisehealth.in` resolves to the OCI validation ingress.
- Trusted Let's Encrypt TLS is active.
- Chatwoot portal is reachable through `https://support.wisehealth.in`.
- POC Telegram webhook uses the stable hostname rather than the raw IP.
- Telegram reports no custom certificate for the hostname webhook.
- Pending Telegram updates were cleared after migration.
- Patient Telegram → Chatwoot inbound text works.
- Support Rep → patient Telegram outbound text works.
- The two-way text path was rerun after the hostname migration and passed.
- A new-patient medicine-support scenario was exercised.
- Chatwoot automatic assignment was observed assigning a conversation through its Default Policy when agent presence/availability was active.
- WISE Health Website Inbox is configured and its widget preview has been verified.

### Still open

- Chatwoot → Telegram document attachment.
- Chatwoot → Telegram Rx image.
- Patient → Chatwoot image/document validation.
- Shared/persistent Active Storage.
- Clean, repeatable new-conversation assignment test.
- Native `wisehealth.in/support` browser E2E.
- Final RBAC and operational hand-off.

The two-way text Telegram path is the **regression baseline**. Attachment/media changes must not regress this path.



# 41. Rails Active Storage → OCI S3 validation — 2026-10-02

The attachment/storage investigation progressed through an isolated Rails Active Storage probe before any persistent container change.

The live WEB container was launched only for the probe with:

- `ACTIVE_STORAGE_SERVICE=s3_compatible`;
- OCI namespace `ax3kknx0qqfm`;
- region `ap-hyderabad-1`;
- bucket `oracle-oci-bucket-chatwoot-wisehealth`;
- OCI S3-compatible endpoint;
- path-style access enabled.

Rails reported:

```
service=s3_compatible
service_class=ActiveStorage::Service::S3Service
aws-sdk-s3=1.208.0
```

Rails Active Storage then successfully:

- uploaded a temporary object;
- confirmed existence;
- downloaded the object and verified its contents;
- deleted the object;
- verified deletion.

Temporary object:

```
_wise_support_active_storage_probe_20261002
```

The bucket was left empty after the test.

### Significance

The full storage integration path is now proven independently:

```
Chatwoot Rails Active Storage
          ↓
ActiveStorage::Service::S3Service
          ↓
AWS SDK S3 1.208.0
          ↓
OCI Object Storage S3 Compatibility API
          ↓
WISE Support attachment bucket
```

No persistent Chatwoot storage configuration was changed by this probe.

### Next controlled change

Before recreating WEB/WORKER, capture their current container creation parameters and environment so the proven rehearsal topology can be reproduced without accidentally changing:

- PostgreSQL connectivity;
- Redis connectivity;
- SECRET_KEY_BASE;
- network membership;
- ports;
- Telegram configuration;
- Nginx ingress;
- worker command.

Then apply the same S3-compatible Active Storage configuration to both WEB and WORKER and verify the resulting runtime before media E2E.


# 42. Persistent Active Storage remediation — 2026-10-02

The previously isolated Rails Active Storage → OCI probe was followed by the controlled WEB and WORKER runtime change.

## Evidence preservation

Before replacing the WEB runtime, the recoverable local Active Storage files were copied to:

`~/wise-support-storage-backup-20261002/`

The backup contains the three previously identified 8-byte diagnostic objects. They were preserved for forensic correlation only and were **not** copied into OCI Object Storage.

The prior WEB and WORKER container definitions were also preserved for rollback.

## WEB runtime change

The previous WEB container was preserved as:

`wise-support-chat-web-disk-20261002`

A replacement WEB container was created from the same immutable image:

`ghcr.io/wisedoctor/wise-support-chat:sha-a6b2176`

with the OCI S3-compatible Active Storage configuration.

The replacement started successfully on `127.0.0.1:3000`.

Live Rails verification:

```
service=s3_compatible
class=ActiveStorage::Service::S3Service
```

A live Rails Active Storage probe from the running WEB container then successfully performed PUT, EXIST, DOWNLOAD and DELETE, with deletion verified.

## WORKER runtime change

The previous WORKER container was preserved as:

`wise-support-chat-worker-disk-20261002`

A replacement WORKER was created from the same immutable image and the same OCI Active Storage configuration.

The replacement started successfully and Sidekiq resumed normal scheduled/background job processing.

Live Rails verification:

```
service=s3_compatible
class=ActiveStorage::Service::S3Service
```

## Current storage topology

The runtime configuration is now:

```
                 OCI Object Storage
          oracle-oci-bucket-chatwoot-wisehealth
                         |
                Active Storage S3Service
                         |
             +-----------+-----------+
             |                       |
        Chatwoot WEB           Chatwoot WORKER
        Rails/Puma                 Sidekiq
```

The storage backend change is now persistent in the recreated WEB and WORKER containers.

## Rollback state retained

The old WEB and WORKER containers remain preserved and should not be removed until the attachment/media regression is complete.

No PostgreSQL, Redis, Nginx, Telegram webhook, or bot configuration was changed as part of this storage remediation.

## Current status

**Storage infrastructure remediation: PASS.**

The remaining proof is application-level media E2E:

- Chatwoot → Telegram document;
- Chatwoot → Telegram Rx image;
- Patient → Chatwoot image/document;
- Telegram two-way text regression after the storage change.

Credential hygiene remains outstanding: the OCI secret key used during setup was exposed during diagnostics and must be rotated before treating the environment as production-safe. The secret itself is intentionally not recorded here.


# 43. Post-remediation attachment E2E checkpoint — 2026-10-02

The first real attachment tests after the WEB + WORKER OCI Active Storage migration have now been completed.

## Outbound Chatwoot → Telegram

The previously failing outbound attachment path is now working for the tested cases:

- `.txt` document: delivered to Telegram patient — **PASS**;
- image: delivered to Telegram patient — **PASS**.

This is the first application-level evidence that the persistent shared OCI Active Storage remediation addressed the original outbound attachment delivery failure.

## Inbound Telegram → Chatwoot

The inbound attachment messages reach Chatwoot, but retrieval remains broken:

- document: message received, attachment opening/download fails;
- image: message received, attachment cannot be downloaded/rendered.

One direct OCI object request returned `NoSuchKey`, showing that the referenced object key was not present in the bucket at retrieval time.

The exact inbound pipeline failure remains to be traced; no further storage architecture change should be assumed necessary until that trace is complete.

## Duplicate inbound attachment behaviour

The same inbound attachment message is being displayed multiple times. One document test produced three copies, and refreshing the **Mine** inbox appeared to increase the visible count further. The same pattern was observed for the image attachment.

This is a separate investigation track. Current evidence does not yet establish whether the duplication occurs during Telegram webhook processing, Sidekiq processing, DB persistence, API response/pagination, or browser refresh/rendering.

## Current pilot-prep disposition

**Improved / proven:**

- shared OCI Active Storage runtime;
- Chatwoot → Telegram document delivery;
- Chatwoot → Telegram image delivery.

**Still open:**

- Telegram → Chatwoot document retrieval;
- Telegram → Chatwoot image retrieval;
- duplicate inbound attachment messages;
- final attachment capability gate.

The proven two-way text path remains the regression baseline.


# 44. Telegram retry/idempotency application checkpoint — 2026-10-03

The inbound attachment duplication investigation has now reached a controlled application-fix checkpoint.

## Source

- Branch: `fix/telegram-retry-idempotency`
- HEAD: `a8e85786f`
- Latest commit: `fix(telegram): use attachment file blob for retry repair`

The implementation detects an existing Telegram message using the Telegram `message_id` stored as Chatwoot `source_id`. If the event is retried, the service repairs missing attachment state on the existing message instead of creating a second message.

## Local validation

The corrected source was verified in the test-capable image:

`wise-support-chat:test-retry-idempotency`

Focused RSpec result:

```
35 examples, 3 failures
```

The two attachment-related failures previously caused by the incorrect `attachment.blob` test/model API are no longer present.

The remaining three failures are the existing conversation-selection examples and are explicitly outside this fix's scope.

## Published candidate

Immutable GHCR digest:

`sha256:8212ed18698c959105376a0f3c1eef1780e6cd096ece885e83cb07ea28e0ccb0`

Deployment reference:

`ghcr.io/wisedoctor/wise-support-chat@sha256:8212ed18698c959105376a0f3c1eef1780e6cd096ece885e83cb07ea28e0ccb0`

Rollback image:

`ghcr.io/wisedoctor/wise-support-chat:sha-a6b2176`

## Next controlled change

Only WEB and WORKER should change for the OCI validation. Preserve:

- PostgreSQL;
- Redis;
- Nginx;
- DNS/TLS;
- Telegram webhook ownership;
- both Telegram bot identities;
- OCI Active Storage configuration;
- stable hostname ingress.

Required regression order:

1. container health;
2. Active Storage runtime verification;
3. two-way Telegram text;
4. fresh inbound attachment;
5. duplicate/retry scenario;
6. attachment retrieval;
7. rollback readiness.

No production-safe or pilot-ready conclusion is recorded until the OCI runtime result is captured.


---

# 45. OCI recovery and AWS-hosted restoration checkpoint — 2026-12-18

This section records the recovery work after the original OCI VM became intermittently inaccessible and the decision was made to restore the existing Chatwoot instance on a temporary AWS EC2 recovery host. This is an in-progress recovery record, not a declaration that the service is restored.

## Recovery source preservation

- Original OCI boot-volume filesystem was mounted read-only for recovery inspection.
- Original PostgreSQL and Redis data directories were copied to working recovery copies; the original source remains untouched.
- Original OCI VM: `wise-support-chat-oci-validation`, public IP historically `140.245.237.47`.
- Temporary AWS recovery VM: `wise-support-chat-recovery-02`, Ubuntu 24.04 x86_64, EC2 `t3.medium`, 4 GiB RAM, public IP `13.232.143.4`.
- AWS inbound security group is SSH-only; PostgreSQL and Redis must not be exposed publicly.
- The original OCI VM is a low-memory recovery environment (approximately 0.5 GiB usable RAM observed on the recovery instance). SSH TCP connectivity succeeded while SSH banner exchange was intermittently delayed/timed out. Avoid expensive scans/package operations on this host.

## Recovered immutable runtime and data

- Original PostgreSQL image: `pgvector/pgvector:pg16`, PostgreSQL 16.15, pgvector 0.8.6.
- Original Redis image: `redis:7-alpine`, Redis 7.4.11.
- Original final Chatwoot image: `ghcr.io/wisedoctor/wise-support-chat@sha256:fc11023a6f146ca475bd003a2071d6dc54f0dbaa2d3c868c792e8f1acad3df19`.
- The Chatwoot image archive was reconstructed from the original OCI containerd content store, transferred to AWS and SHA-256 verified before import.
- The PostgreSQL working copy completed automatic crash recovery and became ready for connections. The recovered `chatwoot_production` database contains 105 public tables; key Chatwoot tables and baseline records were verified.
- The Redis working copy loaded its RDB/AOF state and returned `PONG`; current keyspace observation was 167 live keys.
- PostgreSQL and Redis are running as containerd tasks on AWS. Pristine copies remain separate from the active working copies.

## Original runtime configuration recovered

- Final WEB and WORKER containers used the same immutable Chatwoot image.
- WEB command: `bundle exec rails server -b 0.0.0.0 -p 3000`.
- WORKER command: `bundle exec sidekiq -C config/sidekiq.yml`.
- Both use `/app` as working directory and `RAILS_ENV=production`.
- Original WEB host binding was `127.0.0.1:3000`; no public application port was intended.
- Original Nginx virtual host: `support.wisehealth.in`, TLS termination on 443, proxy upstream `http://127.0.0.1:3000`, forwarding Host/client/protocol headers and WebSocket upgrade headers.
- Original Let's Encrypt live certificate symlinks and archive files were present on the recovered filesystem. The private key is sensitive; do not copy it into Git, logs or chat. Prefer issuing a fresh certificate on AWS during cutover.
- Original Docker network: `wise-support-net`, bridge subnet `172.18.0.0/16`, gateway `172.18.0.1`; original service endpoints were PostgreSQL `.2`, Redis `.3`, WEB `.4`, and final WORKER `.6`. Docker embedded DNS was enabled on this user-defined bridge.
- Original WEB/WORKER container metadata reported no Docker-managed mounts.

## Object storage configuration

The original runtime uses OCI Object Storage through the S3-compatible Active Storage service:

- `ACTIVE_STORAGE_SERVICE=s3_compatible`
- endpoint in OCI region `ap-hyderabad-1`
- bucket `oracle-oci-bucket-chatwoot-wisehealth`
- path-style access enabled
- frontend URL `https://support.wisehealth.in`

The original environment file was extracted without printing values, transferred OCI → Windows → AWS, and installed on AWS as `/etc/wise-chatwoot.env` with owner `root:root`, mode `0600`. It contains production secrets and must never be pasted into chat, committed, or displayed. Credentials previously exposed during troubleshooting should be rotated before public reactivation.

## Volume inventory finding

The original Docker volumes directory contained:
- `wise-support-postgres-data` — production PostgreSQL data; recovered.
- `wise-support-redis-data` — production Redis data; recovered.
- one anonymous volume mounted by the unrelated `wizardly_greider` PostgreSQL test container; its `_data` directory was empty.

No separate named Chatwoot upload volume was found. The configured OCI S3-compatible bucket is the intended Active Storage backend. The original Docker `metadata.db` was not SQLite; no attempt was made to modify or repair it.

## AWS containerd networking finding — in progress

The AWS recovery host uses containerd directly rather than Docker Engine/Compose. The current PostgreSQL and Redis tasks each run in their own network namespace, distinct from the host:

- host PID 1: `net:[4026531833]`
- PostgreSQL task PID 5899: `net:[4026532223]`
- Redis task PID 6914: `net:[4026532289]`

Consequently, neither service is listening on the AWS host's loopback namespace; checking host sockets on 5432/6379 returned no listeners. The tasks are running, but this does not by itself prove Chatwoot can reach them.

The installed `ctr run` supports `--net-host` and `--with-ns`. No networking topology change has yet been applied. Before restarting either data service, choose and document a controlled networking arrangement that keeps PostgreSQL and Redis bound to loopback or otherwise private. Do not expose 5432/6379 to the internet. Do not assume Docker bridge DNS or service-name resolution exists under this standalone containerd setup.

## Current recovery status at this checkpoint

- PostgreSQL: recovered and running on AWS working copy.
- Redis: recovered and running on AWS working copy.
- Exact final Chatwoot image: imported and runtime smoke-tested (Ruby 3.4.4, Bundler 2.5.16, Rails 7.2.3.1).
- Original WEB/WORKER configuration: inspected.
- Environment file: transferred and secured on AWS.
- Nginx virtual host and original TLS lineage: inspected.
- Chatwoot WEB/WORKER: **not yet started**.
- AWS Nginx/HTTPS and DNS cutover: **not yet configured**.
- Functional login, inbox, attachment, Telegram and browser E2E: **not yet revalidated after recovery**.

## Recovery operating rules

1. Keep the original OCI source filesystem read-only.
2. Keep pristine AWS data copies untouched; operate only on designated working copies.
3. Verify before every state-changing command; one controlled change at a time.
4. Keep AWS inbound access restricted; never publish database/cache ports.
5. Do not mix or change the two Telegram bot identities/webhooks during infrastructure recovery.
6. Do not claim restoration until local HTTP, public HTTPS, login, database persistence, object-storage attachment access and required integration checks have been validated.
7. Continue this log at each meaningful environment checkpoint. Keep functional smoke/E2E evidence distinct from environment setup facts.


---

# 46. AWS application-stack restoration and BCP/DR documentation — 2026-12-18

This checkpoint supersedes the earlier in-progress networking and "WEB/WORKER not started" statements in Section 45. It records the verified AWS runtime after the database/cache network correction.

## Business/architecture documentation

Created the reusable BCP/DR reference:

`docs/WISE-SUPPORT-BUSINESS-CONTINUITY-DISASTER-RECOVERY-BCP-DR.md`

It documents:
- the business purpose of WISE Support and the customer/support-representative experience;
- the responsibilities of Nginx, Rails web, PostgreSQL, Redis, Sidekiq, OCI Object Storage, DNS and external channel providers;
- channel-specific acceptance checks for website live chat, Telegram and email;
- the AWS recovery baseline and explicit distinction between verified and pending capabilities;
- continuity principles, RTO/RPO definitions, source preservation, security controls and rollback considerations;
- a phased replacement-host runbook and the standardisation work required to make OCI lift-and-shift repeatable.

The intended permanent compute target is an OCI Always Free-eligible 2 OCPU / 4 GB VM, subject to current region capacity and account/shape eligibility. The current AWS host is temporary.

## PostgreSQL authentication and host networking

The standalone containerd tasks originally had separate network namespaces. The recovery arrangement now uses host networking for the services, while binding both data services exclusively to loopback.

PostgreSQL:
- Working data directory: `/var/lib/wise-pg-recovery-test`.
- A pre-change copy of `pg_hba.conf` was retained at `/var/lib/wise-pg-recovery-test/pg_hba.conf.pre-network-change`.
- Both files retain UID:GID `999:70`, mode `0600`; original and backup checksums matched before the edit.
- The two loopback TCP rules in `pg_hba.conf` were changed from `trust` to `scram-sha-256`; Unix-socket and replication rules were left unchanged.
- `pg_hba_file_rules` reported zero syntax errors and `pg_reload_conf()` returned true.
- PostgreSQL was stopped cleanly; `pg_controldata` reported cluster state `shut down` before restart.
- Recreated with host networking and `listen_addresses=127.0.0.1`.
- Verified ready at `127.0.0.1:5432`; host socket inspection showed only `127.0.0.1:5432`.
- TCP SCRAM authentication succeeded for `chatwoot` / `chatwoot_production`; the query returned server address `127.0.0.1` and port `5432`.
- Existing database password was not reset.

Redis:
- Working data directory: `/var/lib/wise-redis-recovery`.
- Standalone `dump.rdb` checksum validation passed.
- AOF manifest referenced `appendonly.aof.29.base.rdb` and `appendonly.aof.29.incr.aof`, sequence 29.
- AOF base RDB checksum validation passed.
- The incremental AOF checker required a writable file; validation was therefore performed on a disposable copy under `/var/lib/wise-redis-aof-check`. The recovered working and pristine copies were not used for this writable validation.
- AOF checker reported the full 1,193,813-byte incremental file valid, with `diff=0`.
- Redis was stopped and recreated with host networking, `--bind 127.0.0.1`, `--protected-mode yes`, and `--appendonly yes`.
- Verified `PONG`; host socket inspection showed only `127.0.0.1:6379`.
- `INFO persistence` reported loading complete, AOF enabled, last rewrite status `ok`, last write status `ok`, and no pending AOF fsync operations.
- Redis has no configured `requirepass`; its protection on this host depends on loopback-only binding, protected mode and the SSH-only cloud security group. Do not relax these controls or expose port 6379.

## Recovery environment configuration

- Original `/etc/wise-chatwoot.env` remains unchanged, owner `root:root`, mode `0600`.
- Created `/etc/wise-chatwoot-recovery.env`, owner `root:root`, mode `0600`.
- Recovery-specific overrides only:
  - `POSTGRES_HOST=127.0.0.1`
  - `REDIS_URL=redis://127.0.0.1:6379`
- Other application settings and secrets were copied from the original secured environment file; values were not printed or committed.
- Original Docker service DNS names `wise-support-postgres` and `wise-support-redis` are not used in the AWS standalone containerd topology.

## Chatwoot application processes

Using the recovered immutable image `ghcr.io/wisedoctor/wise-support-chat:sha-fc11023` (same digest recorded in Section 45):

- WEB task: `chatwoot-web-recovery`
- WEB command: `bundle exec rails server -b 127.0.0.1 -p 3000`
- WEB uses host networking and `/etc/wise-chatwoot-recovery.env`.
- Host-local `curl` to `http://127.0.0.1:3000/` returned `HTTP/1.1 200 OK`.
- WORKER task: `chatwoot-worker-recovery`
- WORKER command: `bundle exec sidekiq -C config/sidekiq.yml`
- WORKER uses the same image, host networking and recovery environment file.
- Task inspection showed both WEB and WORKER running; process inspection showed Sidekiq 7.3.10 with configured 12-thread capacity.
- The first attempt to run curl inside the Chatwoot image failed because curl is not installed there; host-side curl was used successfully instead.
- Worker stdout/stderr are attached to containerd pipes. A full worker log/queue execution review is still pending; process existence alone is not proof that every background job succeeds.

## Current AWS checkpoint after this work

| Component | Verified state |
|---|---|
| PostgreSQL | Running; SCRAM TCP auth works; loopback-only 5432 |
| Redis | Running; PONG; RDB/AOF validation passed; loopback-only 6379 |
| Chatwoot WEB | Running; host-local HTTP 200 |
| Sidekiq WORKER | Running; process inspected |
| Original OCI source | Preserved read-only |
| Pristine AWS data copies | Preserved separately |
| AWS security group | SSH-only |
| Nginx / trusted HTTPS | Not yet configured |
| DNS cutover | Not performed |
| Agent browser/login and inbox E2E | Pending |
| Object-storage access and attachment E2E | Pending |
| Website chat / Telegram / email E2E | Pending |
| Backup automation, reboot recovery and monitoring | Pending |

## Portability conclusion

The AWS runtime is now functioning internally, but it is not yet a quick, automated OCI redeployment package. The current AWS implementation uses direct `ctr` commands and host-network namespace sharing. Before the next provider move, standardise and test a parameterised deployment bundle (preferably a documented Compose or equivalent service definition), secret provisioning, persistent paths/ownership, Nginx/TLS templates, firewall rules, health checks and backup/restore scripts on a clean OCI VM.

Do not claim one-command lift-and-shift readiness until that clean-host rehearsal passes. Continue to keep environment facts here and reusable business/operational procedures in the BCP/DR document.


---

# 47. AWS recovery — Nginx reverse proxy installed and locally verified (2026-12-18)

The AWS recovery host now has Nginx installed and enabled as a system service.

Verified environment:
- Ubuntu package: Nginx `1.24.0-2ubuntu7.23`.
- `nginx.service`: active (running), enabled at boot.
- Dedicated site: `/etc/nginx/sites-available/support.wisehealth.in`, enabled through `/etc/nginx/sites-enabled/support.wisehealth.in`.
- Default Nginx site disabled.
- Dedicated WebSocket map: `/etc/nginx/conf.d/wise-chatwoot-websocket.conf`.
- HTTP virtual host: `support.wisehealth.in`, listening on TCP 80.
- Upstream: `http://127.0.0.1:3000` (Chatwoot web).
- Proxy preserves Host, client IP and forwarded protocol; WebSocket upgrade headers are configured; request body limit is 100 MB; proxy buffering is disabled and long-lived read/send timeouts are configured.

Validation evidence:
- `sudo nginx -t`: syntax OK and configuration test successful.
- Local request with Host header to `http://127.0.0.1/` returned `HTTP/1.1 200 OK`.
- Response contained Chatwoot HTML/assets and a Chatwoot session cookie, proving the Nginx-to-Rails reverse-proxy path rather than a default static page.

Business/operational significance:
- The AWS host now has the intended HTTP web gateway between the public hostname and the private Chatwoot Rails listener.
- Chatwoot is not yet publicly available at the canonical hostname.
- DNS still resolves `support.wisehealth.in` to the former OCI address `140.245.237.47`; AWS recovery public address is `13.232.143.4`.
- Nginx is listening on port 80, but cloud security-group ingress remains SSH-only at this checkpoint.
- Trusted TLS certificate issuance, public HTTP/HTTPS ingress, DNS cutover, browser/agent validation, WebSocket E2E, object-storage/attachment validation and channel E2E remain pending.
- PostgreSQL remains loopback-only on `127.0.0.1:5432`; Redis remains loopback-only on `127.0.0.1:6379`. Neither is to be opened publicly.
- No Telegram webhook or bot configuration was changed. In particular, the existing `@wescura_support_bot` and rehearsal `@wise_chatwoot_poc_bot` remain separate.

This is a verified reverse-proxy milestone, not public-service restoration or production-readiness approval.


---

# 48. AWS recovery — public HTTP ingress verified from external client (2026-12-18)

After adding inbound TCP 80 (HTTP) and TCP 443 (HTTPS) rules to the AWS recovery instance security group, an external test was performed from the Windows operator workstation:

```
curl.exe -I --connect-timeout 10 -H "Host: support.wisehealth.in" http://13.232.143.4/
```

Observed:
- `HTTP/1.1 200 OK`
- `Server: nginx/1.24.0 (Ubuntu)`
- Chatwoot response headers, asset preload links and session cookie present.

The request used the AWS public IP and an explicit Host header. Since `curl -I` issues a HEAD request, the reported `Content-Length: 0` is not evidence of an empty application page; the response headers and session cookie establish that the application handled the request.

Verified path:
```
External workstation / Internet
  → AWS public IP 13.232.143.4 :80
  → AWS Nginx
  → Chatwoot Rails 127.0.0.1:3000
  → HTTP 200
```

Business significance: the AWS recovery host is now externally reachable over HTTP through the intended reverse proxy. This proves public network ingress and application response, but does not yet provide the canonical hostname or secure HTTPS experience.

DNS remains unchanged and resolves `support.wisehealth.in` to the former OCI IP `140.245.237.47`. The next ingress phase must coordinate DNS and trusted certificate issuance. Do not claim user-facing restoration until the canonical hostname resolves to AWS and trusted HTTPS/browser validation succeeds.

Security boundary: public TCP 80/443 are authorised at the AWS security group; PostgreSQL 5432 and Redis 6379 remain loopback-only and must not be opened. No Telegram bot/webhook changes were made.


---

# 49. AWS recovery — DNS authority and cutover strategy confirmed (2026-12-18)

External DNS lookup from the operator workstation confirmed:
- Authoritative nameservers for `wisehealth.in`: `ns1.vercel-dns.com` and `ns2.vercel-dns.com`.
- Current `support.wisehealth.in` A resolution: `140.245.237.47` (former OCI host).
- AWS recovery host public IPv4: `13.232.143.4`.

Operational decision:
- Manage the eventual hostname A-record change through Vercel DNS.
- Do not change the A record yet.
- Prefer DNS-01 domain validation for the trusted TLS certificate so AWS HTTPS can be configured and tested while the canonical hostname continues resolving to OCI.
- After certificate installation and AWS HTTPS validation, coordinate the A-record cutover to `13.232.143.4`.

This sequence reduces the risk of directing users to the recovery host before trusted HTTPS is ready. The DNS record and public user traffic remain on OCI at this checkpoint. No DNS records, certificates or Telegram webhooks were changed by this lookup.


## 50. AWS trusted HTTPS ingress validated — 2026-12-18

A Let's Encrypt certificate was issued successfully for `support.wisehealth.in` using the manual DNS-01 challenge. The challenge TXT record was published in Vercel DNS and independently observed through Cloudflare (1.1.1.1) and Google (8.8.8.8) public resolvers before validation completed.

Certificate files on AWS:
- Full chain: `/etc/letsencrypt/live/support.wisehealth.in/fullchain.pem`
- Private key: `/etc/letsencrypt/live/support.wisehealth.in/privkey.pem`
- Reported expiry: 2027-03-18

Nginx was configured with a separate TLS virtual host on TCP 443, retaining the existing HTTP virtual host and the Chatwoot reverse-proxy/WebSocket headers. `sudo nginx -t` passed and Nginx was reloaded successfully.

An external Windows workstation then tested the AWS endpoint directly using curl's `--resolve` option, mapping `support.wisehealth.in:443` to `13.232.143.4` without changing public DNS. The HTTPS request completed without a Schannel certificate-trust/hostname error and returned `HTTP/1.1 200 OK` from Nginx with Chatwoot response headers, asset preload links and a session cookie. The request used HEAD; its `Content-Length: 0` is expected and does not indicate an empty application page.

Important limitations and remaining work:
- Vercel's canonical A record remains pointed at OCI `140.245.237.47`; AWS is `13.232.143.4`.
- Certificate issuance used Certbot manual DNS mode; automatic renewal is not configured. A renewal procedure or DNS-provider automation must be established before expiry.
- Direct AWS HTTPS ingress is verified; canonical DNS cutover, browser login, ActionCable/WebSocket E2E, object-storage/attachment checks, channel E2E, reboot persistence, backup and monitoring checks remain pending.
- No Telegram bot or webhook configuration was changed.


## 51. AWS HTTPS full-page GET response verified — 2026-12-18

A second external Windows workstation test used a normal GET request (not HEAD) while explicitly resolving `support.wisehealth.in:443` to AWS `13.232.143.4`. The request used the trusted hostname and certificate and discarded the response body locally while retaining response headers.

Observed:
- `HTTP/1.1 200 OK`
- `Content-Type: text/html; charset=utf-8`
- `Content-Length: 10502`
- Chatwoot dashboard asset preload links
- Chatwoot session cookie
- Rails request ID and runtime headers

This confirms that AWS Nginx and the Chatwoot Rails application served a non-empty HTML response over trusted HTTPS. This is stronger evidence than the preceding HEAD-only test, but it does not yet establish interactive browser login, JavaScript asset loading, ActionCable/WebSocket, agent workflows or channel E2E.

Canonical DNS remains pointed at OCI `140.245.237.47`; no DNS cutover or Telegram webhook change has been made.


## 52. AWS Chatwoot login page reached in browser — 2026-12-18

The operator added a temporary Windows hosts-file override mapping `support.wisehealth.in` to AWS `13.232.143.4`, flushed the Windows DNS resolver cache from an elevated PowerShell session, and opened `https://support.wisehealth.in` in Chrome.

The browser displayed the Chatwoot login screen without a reported certificate/security warning. This confirms browser-level hostname resolution to the AWS recovery host, trusted HTTPS presentation and delivery of the Chatwoot login interface.

The hosts-file override is local to the operator's Windows machine and does not change public Vercel DNS. The canonical public A record remains pointed at OCI `140.245.237.47`. Agent authentication, dashboard access, JavaScript/runtime behaviour, ActionCable/WebSocket, inbox operations, object storage/attachments and channel E2E remain to be tested. No Telegram bot or webhook configuration was changed.


## 53. Existing Chatwoot agent login and restored data verified — 2026-12-18

The existing Chatwoot user identities were inspected read-only through the running Rails application/database. The operator identified their original login email and successfully authenticated in the AWS-recovered Chatwoot portal using the existing credentials.

The operator confirmed that the portal loaded with the old data intact. This is the first successful agent authentication against the restored AWS application and confirms that the restored database, existing user identity and preserved application authentication/session configuration are working together.

This is a major business-acceptance milestone, but it is not full service restoration. Continue validating account/inbox visibility, conversation history and message contents, assignment, ActionCable/WebSocket updates, website live chat, attachments/object storage and each messaging channel separately. Public DNS still points to OCI `140.245.237.47`; the AWS browser test used a local Windows hosts-file override to `13.232.143.4`. Do not remove that override until the AWS validation sequence is complete. No Telegram bot or webhook configuration was changed.


## 54. Restored inbox inventory and website-chat reuse opportunity — 2026-12-18

The operator inspected Chatwoot Settings → Inboxes in the AWS-recovered browser session. The UI displayed all three existing inboxes:
- `WISE Health Email Support` — Email, `wisehealth.ops@gmail.com`.
- `WISE Health™ Support` — Website, configured for `https://wisehealth.in`.
- `Wise_chatwoot_poc_bot` — Telegram, `@wise_chatwoot_poc_bot`.

The operator confirmed that the previous information/data is intact. The website inbox is a candidate for embedding on the dedicated `wisehealth.in/support` page, including patient and partner support experiences. Reusing this inbox would provide a common support queue; the page/persona should be captured through a clear pre-chat prompt or conversation custom attribute so agents can distinguish patient vs partner context. If separate routing, access, SLAs or reporting are required, evaluate separate website inboxes rather than assuming one shared inbox provides isolation.

Important bot distinction: the Telegram inbox visible here is the rehearsal bot `@wise_chatwoot_poc_bot`, not the existing WISE Support bot `@wescura_support_bot`. Do not mix their tokens, inboxes or webhook ownership.

This inventory confirms UI visibility, not yet functional acceptance of each channel. Continue with conversation/message history inspection, live updates, website widget validation, email and Telegram channel tests, attachments and object storage. Public DNS remains pointed at OCI; the AWS browser session uses a local hosts-file override.


## 55. Existing website inbox configuration inspected — 2026-12-18

The operator inspected the restored `WISE Health™ Support` website inbox settings in the AWS Chatwoot UI. The screenshots show:
- Website domain configured as `https://wisehealth.in`.
- Widget colour `#3EDB3F`.
- File picker, emoji picker and end-conversation control enabled.
- Channel greeting enabled with an existing WISE Health support welcome message.
- Email collection enabled.
- Conversation continuity via email enabled.
- Messages after conversation resolution enabled.
- Identity validation requirement disabled.
- Allowed Domains field blank; the UI states that blank allows all domains and is not recommended for production.
- The operator's agent presence is shown as available in the UI.

No settings were changed during this inspection.

Operational interpretation:
- The blank Allowed Domains setting should be restricted to the actual approved embedding origins before public rollout. Confirm whether patient and partner support pages are on the same host or additional subdomains, then allow only those exact required domains.
- Keep identity validation disabled for a public anonymous widget unless/until a trusted backend issues and signs Chatwoot identity tokens. Never expose the inbox identity-validation secret in browser code.
- Existing file-picker configuration is visible, but attachment upload/download and object-storage operation remain unverified.
- Agent availability is a UI observation; real-time presence/ActionCable and assignment behaviour still require functional tests.

The website inbox remains a candidate shared entry point for patient and partner support. Capture visitor persona/source and assess whether shared routing is appropriate before making configuration changes.


## 56. Website inbox domain restriction and pre-chat form inspected — 2026-12-18

The operator confirmed that the Website Inbox Allowed Domains configuration has been restricted to `wisehealth.in`. This replaces the previously observed blank/all-domains-allowed state. The exact saved value was not independently re-opened in the latest screenshot, so record this as operator-confirmed.

The Pre Chat Form screenshot shows:
- Pre-chat form enabled.
- Introductory prompt: "Share your queries or comments here."
- Available standard fields: `emailAddress` (email), `fullName` (text), and `phoneNumber` (text).
- The visible field toggles appear off for all three fields in the screenshot; the email Required checkbox appears checked but the field itself appears disabled. Confirm actual preview behaviour before relying on collection of any field.
- No patient/partner persona field is shown among these standard fields.

No pre-chat form changes were made during inspection.

Design note: the existing standard pre-chat fields can collect basic contact information, but do not by themselves distinguish patient from partner. Prefer passing a trusted source/persona marker from the relevant first-party page using supported Chatwoot widget custom attributes or separate page-specific widget configuration, then verify that the attribute appears on the conversation. Do not assume a visitor-supplied free-text value is authenticated identity. Keep the existing widget token public; never expose the separate identity-validation secret.

The operator's intended support entry points are the dedicated patient and partner support experiences under the WISE Health website. Confirm the exact hostnames used by both before treating the Allowed Domains restriction as complete; an apex-domain entry may not automatically cover distinct subdomains in every configuration.

## 57. Widget preview limitation and patient-portal workstream boundary — 2026-12-18

The operator confirmed that the Chatwoot inbox Settings-page Preview is a static/mock preview: clicking its "Start Conversation" control does not launch an interactive conversation. It must not be treated as an end-to-end widget test. Functional widget validation requires embedding the SDK in a real page served from an allowed origin and testing the browser-to-Chatwoot conversation path.

The operator requested that the low-level Chatwoot widget configuration investigation stop for now. Preserve the inspected configuration and recovery evidence in this changelog and the BCP/DR record; do not continue changing inbox settings or attempting to make the Settings preview interactive.

The active product work returns to the WISE Health patient portal. The core portal owns patient-facing navigation and the Help & Support journey; Chatwoot remains a support provider/backend integration, not the identity of the patient-facing experience. Keep support integration as a placeholder/hook until the patient-portal journey is ready for the separately sequenced real widget integration. The established public Help & Support route is `/support`; do not conflate it with the staff Chatwoot portal hostname `support.wisehealth.in`.
