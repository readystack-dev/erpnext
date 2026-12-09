# ERPNext v16.53.0 — ReadyStack release `v16.53.0-CE-ubuntu24.04-r9`

Generated 2026-12-08 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/erpnext:v16.53.0-CE-ubuntu24.04-r9` (linux/amd64). Index digest `sha256:4ae46bb1bb0e006120c8cc6ccaa42817f046dec56b57a50602ec6f1857ebadf9` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:0aec593651cf0d2c9046be10aad46b2f04ff738c86c924cb356f896b4a961e64` [`TARGET_DIGEST.txt`].
- **Upstream:** ERPNext v16.53.0 built from source at `v16.53.0` of https://github.com/frappe/erpnext — upstream notes: https://github.com/frappe/erpnext/releases/tag/v16.53.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `frappe`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v16.53.0-CE-ubuntu24.04-r8`.

## What changed in this release

- Upstream version unchanged (v16.53.0); ReadyStack rebuild.
- ERPNext v16.53.0 is unchanged from the release this supersedes (v16.53.0-CE-ubuntu24.04-r8); this release rebuilds it. Changes: CPython moves from 3.14.10 to 3.14.11 (retiring the 3.14.10 CVE-2026-119170 patch); libpq5 and libpq-dev move from 16.15-0ubuntu0.24.04.1 to 16.16-0ubuntu0.24.04.1 (CVE-2026-116307, CVE-2026-116309, CVE-2026-116315, CVE-2026-116325, ...). Settings, ports and data volumes are those of v16.53.0-CE-ubuntu24.04-r8: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-08)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `frappe` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/erpnext:v16.53.0-CE-ubuntu24.04-r9` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Frappe's bench command writes every command line it runs, in clear text, to /home/frappe/frappe-bench/logs/bench.log (mode 644) inside the container. The entrypoint's first-boot `bench new-site` passes the Administrator password (ADMIN_PASSWORD or the generated one) and DB_ROOT_PASSWORD, your MariaDB root password, as arguments, so both are stored in plain text in that file, as is any secret you later pass to a bench command as an argument (set-admin-password '<new password>', restore --db-root-password, set-config encryption_key). The file is in the container's own filesystem, not in the sites volume: after the first boot, re-create the container (`docker stop` and `docker rm`, then the same `docker run` command; the site, its data and its passwords are kept, and the new bench.log does not have them), type a new Administrator password at the set-admin-password prompt (bench.log then records the command, not the password), and do not copy that logs directory out of the container.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:0aec593651cf0d2c9046be10aad46b2f04ff738c86c924cb356f896b4a961e64`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /api/method/ping` (200), `GET /api/method/frappe.auth.get_logged_user` (200), `GET /api/method/frappe.client.get_count?doctype=Company` (200); the suite checks nothing else.

## Known issues

- **medium** (upstream): Secret written in plain text or to the log by default [`RSD-erpnext-2c484d9d60`]
- **low** (ReadyStack package): Admin handbook: Open carried defect RSD-erpnext-f8c6ff225f still stands: ADMIN_HANDBOOK.md:297 says to move logs with bench backup/restore, but the handbook's own backup section (ADMIN_HANDBOOK.md:1007+) lists only… [`RSD-erpnext-f5efb2f7ea`] (carried from `v16.53.0-CE-ubuntu24.04-r7`, recorded there as `RSD-erpnext-bc6dd51421`)

## Defects fixed

- 6 problems found before release and fixed before it shipped (6 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/erpnext:v16.53.0-CE-ubuntu24.04-r9
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

