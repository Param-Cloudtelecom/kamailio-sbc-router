# kamailio-sbc-router

![License](https://img.shields.io/github/license/Param-Cloudtelecom/kamailio-sbc-router) ![Top Language](https://img.shields.io/github/languages/top/Param-Cloudtelecom/kamailio-sbc-router) ![Last Commit](https://img.shields.io/github/last-commit/Param-Cloudtelecom/kamailio-sbc-router)


A Kamailio-based **Session Border Controller** routing layer for a multi-tenant
Cloud PBX platform. This is the SIP signaling edge that sits in front of a
FreeSWITCH/Asterisk core — it never touches media directly, it routes signaling
and hands media off to `rtpengine` for NAT-safe relay.

## What this solves

In a real multi-tenant VoIP platform, the signaling edge has to handle four
problems at once, independent of whichever core (FreeSWITCH/Asterisk) sits
behind it:

1. **NAT traversal** — most endpoints (softphones, ATAs, desk phones) sit
   behind NAT. Signaling needs `rport`/contact-fixing; media needs an active
   relay so both legs can actually exchange RTP.
2. **Multi-tenancy** — each customer domain (`tenant.cloudpbx.example`) needs its
   own registration space and its own outbound trunk group, without tenants
   being able to see or affect each other's routing.
3. **Carrier failover** — outbound calls go to upstream SIP trunk providers
   that *will* occasionally fail or time out. Failover has to be automatic
   and fast, not "wait for a human to notice."
4. **Abuse protection** — the public SIP edge is a permanent scanning target.
   Malformed/flood traffic needs to be dropped before it reaches usrloc or a
   carrier trunk.

## Architecture

```
                         ┌─────────────────────────┐
 Endpoints / Trunks ───► │   Kamailio (this repo)   │
  (TLS/UDP/TCP :506x)    │  - sanity + flood checks │
                         │  - NAT detection         │
                         │  - tenant domain lookup  │
                         │  - dispatcher failover   │
                         └────────────┬─────────────┘
                                      │ signaling only
                     ┌────────────────┼────────────────┐
                     ▼                ▼                ▼
              rtpengine         tenant A core     tenant B core
             (RTP relay,        (FreeSWITCH)      (FreeSWITCH)
              NAT-safe)
```

## Key files

- [`etc/kamailio.cfg`](etc/kamailio.cfg) — main routing logic: sanity checks,
  NAT handling via `nathelper`/`rtpengine`, per-tenant domain resolution,
  dispatcher-based carrier failover with weighted load balancing.
- [`etc/dispatcher.list`](etc/dispatcher.list) — per-tenant outbound trunk
  groups, each with weighted primary/backup carriers.

## How routing actually works here

1. **Sanity + abuse checks** reject malformed packets and IPs already flagged
   in the `ipban` hash table before anything else runs.
2. **NAT detection** (`nat_uac_test`) flags any endpoint that's behind NAT;
   `rtpengine_manage()` then rewrites SDP so media flows through the relay
   instead of trying (and failing) to go direct.
3. **Tenant resolution** via `domain.so` rejects unknown domains immediately
   — this is what keeps tenants isolated from each other's dialplans.
4. **REGISTER** is saved to `usrloc` per-tenant; **INVITE** to an already
   -registered extension is relayed straight to that tenant's FreeSWITCH core.
5. **Outbound INVITEs** (not matching a local registration) get routed
   through `dispatcher.so` against that tenant's trunk group. On a `5xx` or
   timeout, `failure_route[CARRIER_FAILOVER]` automatically tries the next
   carrier in the same weighted set — no manual intervention.

## Testing it

```bash
# Validate config syntax
kamailio -c -f etc/kamailio.cfg

# Send a synthetic REGISTER to confirm NAT handling + tenant lookup
sipsak -U -C sip:1000@tenant.cloudpbx.example -s sip:1000@sbc.cloudpbx.example

# Watch live SIP ladder while testing - this is the same tool I use for
# production call-flow debugging
sngrep -d any port 5060 or port 5061
```

## What I'd add for a production deployment

- TLS client cert verification per-tenant instead of `tls_verify_client=0`
  (left permissive here for ease of local testing)
- `dispatcher.list` sourced from a database table managed by the Cloud PBX
  provisioning UI, not a static file
- Rate-limiting via `pike.so` per source IP in addition to the `ipban` table
