# WISE Support — AWS Recovery Instance Stop/Start Operations

## 1. Purpose

This runbook records the controlled stop/start procedure for the recovered WISE Support Chatwoot environment hosted on AWS EC2. The procedure serves two purposes:

- reduce idle infrastructure cost while the Support integration work is deferred; and
- rehearse the operational lifecycle needed to bring the recovered service back for integration and end-to-end testing.

This is an **instance lifecycle procedure**, not proof of full application recovery or production readiness.

## 2. Scope and current decision

The AWS recovery environment is intentionally being kept available for later WISE Health patient-portal integration testing. The public DNS cutover for `support.wisehealth.in` remains deferred until that integration test stage.

Approved operating posture:

- Stop the EC2 instance when the recovered Chatwoot stack is not needed.
- Retain its EBS boot volume and all persistent data.
- Start it again when Support integration testing is scheduled.
- Re-validate infrastructure and application health after every start.
- Do not change canonical DNS or Telegram webhook ownership as part of this stop/start exercise.

## 3. Instance identification

| Attribute | Recorded value |
|---|---|
| AWS region | `ap-south-1` (Mumbai) |
| Instance name | `wise-support-chat-recovery-02` |
| Instance ID | `i-0d97a44ddec3719c0` |
| Instance type | `t3.medium` |
| Operating system | Ubuntu 24.04.5 |
| Private IPv4 (recorded before stop) | `172.31.8.182` |
| Public IPv4 (recorded before stop) | `13.232.143.4` |
| Root EBS volume ID | `vol-0e9cb15f8d63ead30` |
| Root EBS volume size | 30 GiB gp3, encrypted |
| KMS key state at stop confirmation screen | Enabled |
| Security group | `wise-recovery-ssh-only` |

The public IPv4 above is the pre-stop address only. The EC2 Instances view after the stop shows no Public IPv4 DNS, Public IPv4 address, Elastic IP, or IPv6 address. Unless an Elastic IP is explicitly associated, a stop/start cycle can result in a different public IPv4 address. Do not assume the old address will return.

## 4. Cost behaviour

When an EC2 instance is in the **Stopped** state:

- EC2 instance compute charges stop.
- The attached EBS volume continues to incur storage charges.
- Any separately allocated Elastic IP or other billable associated resource may continue to incur charges according to its allocation and AWS billing rules.
- The instance's data on EBS is retained.
- The instance is not serving HTTP/HTTPS traffic while stopped.

The AWS Stop instance confirmation dialog for this instance explicitly warned that associated resources continue to incur charges, including EBS volumes and Elastic IP addresses. The post-stop Instances view showed no Elastic IP value. Confirm current billing details in AWS Cost Explorer if a precise estimate is required.

## 5. Controlled stop procedure

### Preconditions

Before stopping:

1. Confirm the selected instance is `wise-support-chat-recovery-02` and instance ID is `i-0d97a44ddec3719c0`.
2. Confirm this is the AWS recovery instance, not the original OCI host.
3. Confirm no Support integration or recovery test is actively using the service.
4. Keep **Skip OS shutdown** unchecked so that EC2 requests a graceful operating-system shutdown.
5. Do not select Terminate.

### Stop

In AWS Console:

1. Open **EC2 → Instances**.
2. Select `wise-support-chat-recovery-02`.
3. Choose **Instance state → Stop instance**.
4. Review the confirmation dialog and associated EBS resource.
5. Leave **Skip OS shutdown** unchecked.
6. Select **Stop**.
7. Wait until the instance state is **Stopped**.

### Record after stop

Capture and record:

- stop date/time (with timezone);
- final EC2 instance state;
- confirmation that the EBS volume remains attached;
- any billing-relevant Elastic IP/public IPv4 allocation state;
- any AWS stop error or warning.

Do not mark the rehearsal complete until the EC2 console confirms **Stopped**. The confirmation dialog alone only establishes that the instance *can* be stopped; it does not prove the stop action completed.

## 6. Start procedure

When Support integration testing is ready:

1. Open **EC2 → Instances**.
2. Select `wise-support-chat-recovery-02`.
3. Choose **Instance state → Start instance**.
4. Wait until the instance reaches **Running** and EC2 status checks pass.
5. Record the new public IPv4 address. Do not assume it is still `13.232.143.4`.
6. Connect over SSH using the approved recovery access method.
7. Verify the Docker/runtime services and application processes.
8. Verify PostgreSQL and Redis are healthy before relying on Chatwoot.
9. Verify Chatwoot Rails responds locally through its loopback binding.
10. Verify the Nginx configuration and service, then test HTTP/HTTPS ingress using the currently intended test method.
11. Verify worker/Sidekiq health and inspect logs for startup or connection errors.
12. Verify object-storage access before testing attachments.
13. Only proceed to browser/widget and channel E2E tests when the relevant DNS/TLS and integration prerequisites are explicitly ready.

### Post-start acceptance checks

At minimum, capture evidence for:

- EC2 state is Running and both status checks pass;
- SSH access works;
- Docker containers/tasks are running as expected;
- PostgreSQL accepts a local health check;
- Redis responds to a local health check;
- Chatwoot Rails health endpoint / local HTTP response succeeds;
- Nginx is active and configuration test passes;
- Sidekiq worker is running;
- logs show no unresolved startup failures.

A successful EC2 start or HTTP 200 response alone is not sufficient to claim full Support service acceptance.

## 7. DNS, TLS and channel boundaries

- Canonical `support.wisehealth.in` DNS remains pointed at the existing OCI destination until the separately approved integration cutover.
- AWS public IP changes after stop/start must not trigger an unplanned DNS change.
- The AWS recovery instance has not yet completed trusted TLS, canonical DNS cutover, browser agent workflow, WebSocket E2E, attachment E2E, or full channel acceptance.
- Do not change Telegram webhook ownership or bot configuration as part of this lifecycle rehearsal.
- Keep the two Telegram bots distinct: `@wescura_support_bot` is the existing WISE Support bot; `@wise_chatwoot_poc_bot` is the rehearsal bot. Do not mix their credentials or webhooks.

## 8. Data and safety safeguards

- **Stop** is the intended action; **Terminate** is prohibited for this cost-saving idle period.
- Do not detach or delete the EBS volume.
- Do not delete or disable the KMS key protecting the encrypted volume.
- Do not expose PostgreSQL (5432) or Redis (6379) publicly.
- Do not print or commit environment files, passwords, API keys, bot tokens, or encryption secrets.
- Preserve stable Chatwoot secrets and database/application configuration across the stop/start cycle.
- If the instance fails to start or the application does not recover, stop and diagnose before changing DNS or replaying external side effects.

## 9. Rehearsal record

### Initial stop — 18 December 2026

The AWS Console **Stop instance** confirmation dialog was reviewed for:

- instance `i-0d97a44ddec3719c0` (`wise-support-chat-recovery-02`);
- stop protection: Disabled;
- result: Can stop;
- associated EBS volume: `vol-0e9cb15f8d63ead30`;
- KMS key state: Enabled;
- **Skip OS shutdown**: unchecked.

The dialog warned that associated resources continue to incur charges, including EBS volumes and Elastic IP addresses. The graceful OS shutdown option was left selected.

**Execution status: COMPLETED — verified in EC2 Instances view.**

The user confirmed the instance now shows:

| Field | Observed value |
|---|---|
| Instance state | **Stopped** |
| Instance ID | `i-0d97a44ddec3719c0` |
| Instance type | `t3.medium` |
| Availability Zone | `ap-south-1b` |
| Public IPv4 DNS | None shown |
| Public IPv4 address | None shown |
| Elastic IP | None shown |
| IPv6 addresses | None shown |
| Security group | `wise-recovery-ssh-only` |
| Monitoring | Disabled |

The EC2 status-check field shows a dash while stopped; this is expected and is not a failed health check. The user-provided console output did not include the exact stop time, so no precise stop timestamp is asserted here.

The root EBS volume is expected to remain attached and billable while the instance is stopped; verify the volume's attachment/state in the EC2 Volumes view if needed. No DNS or Telegram configuration was changed.

### Restart rehearsal

To be completed at the next Support integration test window. Record the start timestamp, new public IP, EC2 status checks, infrastructure health checks, application checks, and any recovery issues here.

## 10. Operational status boundary

Stopping the instance is a cost-control and lifecycle rehearsal. It does not complete the deferred Support production acceptance items. Trusted HTTPS, canonical DNS cutover, browser agent workflow, WebSocket/ActionCable, attachment storage, live WISE Health widget integration, channel E2E, reboot recovery, backups, and monitoring remain separate acceptance activities.
