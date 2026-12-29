# SCo1: Gold (`v1.0.7`)

**SCo1 (Sovereign Category of One)** is a system design where Sovereign Intent is the “Lord of the House,” and every packet, instruction, and data flow must be measured and follow “the House Rules” — independent from whichever hardware, AI, or human that runs it.

**SCo1: Gold** is a self-hosted, prepaid **SIEM Log Assessment, Threat Profiling & Mapping Console**. It sits between your existing log collector and your SIEM database inside your own private environment — filtering noise, forwarding clean signal, and delivering **log assessment**, **behavioral threat profiling**, and **24-vector mapping** from a single built-in UI with no endpoint agent or inline hardware required. **No mutual NDA is required** because logs never leave your building. If ***SCo1: Breakwater*** and **Sovereign Core** govern traffic and access, and ***SCo1: Governor*** governs agents, ***SCo1: Gold*** assesses and cleans the logs.

> **This repository contains public release documentation, configuration templates, checksums, and usage guidance only. No source code is distributed.**

## Release & Checksums (`v1.0.7`, Linux `amd64`)

Download from [**ip-sync.net/gold**](https://ip-sync.net/gold/).

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| `sco1_gold_v1_0_7_user.zip` | `2,479,744` bytes | `e49d852676e11e31bcbf61d50f0ec401842c2dd105a02ed0300c26c1992084af` |
| `sco1-gold` *(inside zip)* | `5,693,440` bytes | `72b6b5832298e7dc957aaa38beee4f44203c4e9f86beb8eef3e89a2e18bbdbb2` |

```bash
unzip sco1_gold_v1_0_7_user.zip -d sco1-gold
cd sco1-gold
sha256sum -c SHA256SUMS.txt
chmod +x sco1-gold
export SCO1_ADMIN_TOKEN="$(openssl rand -hex 24)"
./sco1-gold --config config/gold.json
```

## What Changed in `v1.0.7`

* **Console UI profiler precedence (`H1` fixed):** Reordered `SSH Brute-Force (V08)` and `RDP Brute-Force (V09)` ahead of `SYN Flood (V01)` inside the client-side `runProfiler()` function, matching the server API classification order identically.
* **Non-loopback console auth (`F4` fixed):** When `listen_addr` is bound to a non-loopback address (e.g. `0.0.0.0`), `GET /` enforces authentication (`401` unauthenticated; accepts `Authorization: Bearer $SCO1_ADMIN_TOKEN` or HTTP Basic auth with password `$SCO1_ADMIN_TOKEN`). Loopback (`127.0.0.1`) serves directly.
* Includes all `v1.0.5` fixes: sub-hour C2 beacons (`≥ 15 min`), mixed-port SSH/RDP brute-force (`V08`/`V09`), full Console/API parity, post-forward clean-byte billing, `.meter.anchor` tamper protection, and `--replay-deadletter`.

## Verification Summary (`v1.0.7` & `v1.0.5` Baseline)

* **`H1` (console UI rule order):** Verified `SSH (V08) < RDP (V09) < SYN (V01)` in embedded `index.html`; `node --check` passed on inline scripts.
* **`F4` (non-loopback console auth):** `0.0.0.0 GET /` verified **`HTTP 401`** unauthenticated · **`HTTP 200`** Bearer · **`HTTP 200`** Basic. Loopback `127.0.0.1 GET /` serves **`HTTP 200`**.
* **Package integrity:** `4/4` files inside `sco1_gold_v1_0_7_user.zip` passed `sha256sum -c SHA256SUMS.txt`.
* **External `v1.0.5` re-test baseline:** `36/39` checks passed (`2` not simulatable: vendor license activation, day-14 expiry; sole partial `H1` now fixed in `v1.0.7`), `5/5` simulated traffic-day attack phases detected, `12,212 events/s` sustained load (`0` errors across `372,400` events), and `F3` (JSON-LD 404) closed by removal on `ip-sync.net/gold/`.

## Free Trial, Pricing & Optional Assessments

* **Self-hosted free trial:** First startup automatically activates a **14-day free trial with a 50 GB clean-signal evaluation cap (whichever comes first)** — no static license file and **no mutual NDA required**.

| Tier / Optional Service | Scope | Price (USD) | Est. Annual SIEM Savings *(Illustrative)* |
| --- | --- | --- | --- |
| **Compact** *(Annual prepaid)* | ~100 GB clean/yr *(~1 TB raw)* | **$5,200 / yr** | **~$35,000 – $40,000 / yr** *(80–90% noise avoided)* |
| **Standard** *(Annual prepaid)* | ~500 GB clean/yr *(~5 TB raw)* | **$21,600 / yr** | **~$177,000 – $199,000 / yr** *(80–90% noise avoided)* |
| **Enterprise** *(Annual prepaid)* | ~2,000 GB clean/yr *(~20 TB raw)* | **$63,400 / yr** | **~$707,000 – $795,000 / yr** *(80–90% noise avoided)* |
| **Emergency Rapid Log-Triage** *(Optional)* | 4–24 hr turnaround *(upon direct request)* | **$3,600 – $8,400** flat | *Faster triage & incident-window prep* |
| **Firewall & SIEM Log Assessment** *(Optional)* | 10 business days *(upon direct request; Compact $2,900–$4,300 · Standard $5,300–$8,400)* | **$2,900 – $15,600** | *Identifies noise before next SIEM renewal* |

## Contact

**IPSYNC Net Sdn. Bhd.** · Reg. No. `202401013890 (1559740-H)` · Kuala Lumpur, Malaysia
Email: [sco1@ip-sync.net](mailto:sco1@ip-sync.net) · Web: [https://ip-sync.net/gold/](https://ip-sync.net/gold/)