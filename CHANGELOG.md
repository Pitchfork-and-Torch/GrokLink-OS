# Changelog

## 3.9.3 - Docs and site polish (2026-12-10)

Host and device behavior are unchanged from 3.9.1. Device DFU is not recut. The host simulator ping string stays 3.9.1. The bridge package version is 3.9.3.

- Landing keyboard focus is visible. The mobile menu closes after a section link. The network label contrast is higher.
- The public roadmap labels the USB-stable field unit as v3.7.0.
- The bridge readme no longer calls the package 3.2. Package metadata links the public homepage.
- Build doc title no longer says 3.0.

## 3.9.2 - Public card (2026-10-11)

Host/CI behavior is unchanged from 3.9.1. Device DFU is not recut.
The product infographic, architecture card, and version stamps print 3.9.2.

GrokLink OS - from-scratch research RTOS for multi-radio portable hardware with gated agent autonomy, modular skills, ROM mission catalog, on-device GUI, PC bridge, and multi-LLM signal observability (authorized educational use only).

## 3.9.1 - Host/CI honesty (2026-09-17)

Public cut is **host/CI honesty**. This tag does **not** recut DFU. No over-the-air claims.

Device silicon stays at the last human flash. Last packaged OsRadio in `dist/dfu` is **v3.8.0**. v3.9.0 named a `v3.9.0-radio.dfu` path but did not attach one. Field Card on silicon needs a human `build_dfu.ps1` then flash.

- **GLKFS:** streaming append (no 2048-byte cap), rewrite reuses an extent when it fits, file CRC checked on read, table CRC fail stays **corrupt** (does not reformat).
- **Honest SD probe:** `storage_status.probe` is `posix` | `host_image` | `host_sim` | `no_card` | `no_spi` | `present`. Host `init_device` returns `NOSUPPORT` (`host_sim`). Device still absent without a card ACK. Never a fake RAM disk. Physical cards are never auto-formatted.
- **BLE skeleton:** `tx`, `advertising`, `ipcc` are false. `glk_ble_tick` is a no-op.
- **PC bridge:** skip USB banners, first complete JSON object only. Bench connect fails closed without hanging a TUI.
- **Lab codec tests:** truncated / CRC mismatch / invalid hex / oversize message. GLK1 only.

## 3.9.0 - Field Card (2026-09-05)

The card is the SD. The bench is a tiny Desktop. BLE is a status whisper.

- **GLKFS** over 512-byte blocks: format, mount, remount-surviving files. Host file image is the CI proof.
- Device **SD probe** compiled in. No card / no SPI ACK stays **absent** (ROM-passive). Does not fake a RAM disk.
- `storage_status` JSON adds `backend` (`posix` | `glkfs` | `absent`).
- **Ed25519** `GLKSIG1-ED25519` format on host/CI (pure Python verify). Device still uses GLKSIG1 FNV; `GLK_FEATURE_SIGNED_SKILLS=1` fail-closes unsigned packs. Not secure-boot.
- **BLE skeleton** RPC `ble_status` (`state: skeleton`, `phone_app: false`). No GATT product.
- **Bench Desktop** `groklink-os bench` / `tools/start_bench.ps1`. Observe-only. Not Grok Orbit.
- **USB soak** `tools/usb_soak.ps1` (under 8s, SKIP if no device).
- **CI** `.github/workflows/host-tests.yml` (cmake ctest + pytest). Device DFU stays human-gated.
- GrokRPC API **7**.

## 3.8.0 - Storage, Skills & Persistent Autonomy (2026-07-29)

### Storage

- Full host-first storage service: layout ensure, atomic write, append, exists/remove, FNV integrity markers
- Modes: absent / ok / degraded / corrupt / full / readonly with `storage_status` RPC
- Logical layout under `/groklink` (config, missions, skills, logs, blacklist, vault, state, healthcare)
- Path escape (`..`) denied; fail-closed when media unusable

### Skills

- Hot-load scan (merge with ROM catalog), refcount retain/release, SD hot-unload
- Optional package signature hook (`manifest.sig` / `GLKSIG1`); soft-allow when `GLK_FEATURE_SIGNED_SKILLS=0`
- Risk class mapped; `skill_scan` / `skill_status` / `skill_unload` RPC + bridge CLI

### Persistent vault

- Durable hash-chained append (`vault/events.jsonl` + `chain.meta`) when SD present
- Survives reboot on host-sim; plug-sync compatible; optional operator seal
- RAM ring retained for no-SD / sealed paths

### Spectrum planner hardening

- **Minimum settle** enforced (`GLK_SPECTRUM_SETTLE_MS`) - fixed v3.7 cap that shrunk settle to 200 ms
- Global duty budget window; circuit breaker on radio faults cannot be bypassed
- SubGHz resource arbiter acquire/release; `spectrum_status` / planner telemetry

### Agent / policy / power / GUI

- Mission resume tokens on storage (`state/mission_<id>.resume`)
- Power-aware autonomy deferral (deep_sleep / low battery)
- Policy gates for vault clear/seal and storage-degraded skill load
- ST7567 **STORAGE** page: SD mode, skills count, vault, USB host vs field line
- SAFETY arm feedback clearer when FIELD active

### Bridge

- CLI: `storage-status`, `skill-status`, `skill-scan`, `skill-unload`, `vault-status`, `vault-flush`, `spectrum-status`, `power-status`
- RPC API generation **6**; bridge package **3.8.0**

### Tests & docs

- Host: `test_storage_v38`, `test_spectrum_duty`; policy storage-op checks
- Docs: `docs/STORAGE.md`, release notes, ROADMAP 3.8 done / 3.9 sketch
- **Not a medical device.** MedSec path remains authorized passive research only.

## 3.7.1 - MedSec instrument pack (2026-07-22)

### MedSec / healthcare

- ROM catalog: `medsec_lab_passive_ism`, `fac_rf_snapshot_passive`, `medsec_passive_watch` + skills
- Policy profile **`medsec-strict`**: all TX / GPIO-out / contact / system denied
- SD packs under `sd_card/groklink/healthcare/` + deploy script `scripts/deploy_medsec_packs.ps1`
- RPC `status`: `not_medical_device`, `profile`, `medsec_strict`, disclaimer
- GUI ABOUT/SAFETY: not-medical messaging
- Bridge `groklink-os lab *`: engagement, casefile, anomaly, export, SIEM NDJSON, vault-seal, phi-check, medsec-demo
- Docs: operator runbook, pilot-in-a-box, RoE template, facility RF playbook, risk file, security self-review
- LLM allowlist includes MedSec passive missions only (never TX)

### Notes

- **Not a medical device.** Authorized research / MedSec lab only.
- Independent third-party security review still recommended before hospital pilots.
