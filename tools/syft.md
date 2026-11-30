# Syft (with Grype)

**Syft is a CLI and Go library from Anchore that generates a Software Bill of Materials (SBOM) — a complete, machine-readable inventory of every package in a container image, filesystem, or archive — so you can answer "what are we actually shipping?" without guessing.**

Its companion tool, **Grype**, consumes that SBOM (or scans directly) and matches the packages against vulnerability databases. Together they form a small, composable, open-source supply-chain toolkit that slots into CI with almost no setup.

---

## 1. What problem it solves

When a Log4Shell- or xz-style vulnerability drops, the first question every platform team gets is *"are we affected, and where?"* Without an inventory, the answer means grepping Dockerfiles, lockfiles, and base images across hundreds of repos — and still missing the JAR vendored inside a third-party image or the Go binary that statically links a vulnerable module.

Syft makes the inventory a build artifact. It inspects images layer by layer and recognises dozens of ecosystems — OS packages (apk, dpkg, rpm), language packages (npm, PyPI, Maven/Gradle JARs, Go modules embedded in binaries, Cargo, gems, NuGet, Composer, etc.) — and emits standard formats (**SPDX** and **CycloneDX**) as well as its own lossless JSON.

## 2. Primary use cases and when teams adopt it

| Use case | What it looks like |
|---|---|
| **SBOM per build** | Every image pushed from CI gets an SBOM generated and stored (as a file, an OCI attestation, or uploaded to an SBOM store like Dependency-Track or GUAC). |
| **Fast incident response** | When a CVE lands, query stored SBOMs instead of rescanning everything: "which images contain `xz-utils` 5.6.0?" |
| **Vulnerability gating** | Grype scans the SBOM in CI and fails the build on Critical/High findings that have a fix available. |
| **Compliance** | US EO 14028, the EU Cyber Resilience Act, FedRAMP, and many enterprise procurement processes require SBOMs in SPDX or CycloneDX. |
| **Signed provenance** | Pair with [Cosign](cosign.md) to attach a signed SBOM attestation to an image in the registry, so consumers can verify what's inside. |
| **License audits** | Syft records declared licenses per package, useful for flagging copyleft dependencies. |

**When a team adopts it:** usually when (a) a customer or regulator starts asking for SBOMs, (b) the team realises its scanner is a black box that rescans images from scratch every time, or (c) they're building a supply-chain story (SLSA, signing, admission control) and need an inventory as the foundation.

**Syft vs. Trivy:** [Trivy](trivy.md) is an all-in-one scanner (vulns, misconfig, secrets, SBOM). Syft/Grype take the Unix-philosophy route — one tool inventories, another matches — which makes the SBOM a first-class, reusable artifact. Many teams use Syft for SBOMs even if they scan with something else, and the two interoperate via CycloneDX/SPDX.

---

## 3. Getting started

Install (macOS/Linux):

```bash
brew install syft grype
# or
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin
curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh -s -- -b /usr/local/bin
```

### Example 1 — Inventory an image and emit standard SBOMs

```bash
# Human-readable table of everything in the image
syft python:3.12-slim

# Pull straight from the registry (no Docker daemon needed) and write
# multiple formats in one pass
syft registry:ghcr.io/acme/api:1.4.2 \
  -o syft-json=sbom.syft.json \
  -o cyclonedx-json=sbom.cdx.json \
  -o spdx-json=sbom.spdx.json
```

Source schemes tell Syft where to look: `docker:` (local daemon), `registry:` (pull directly), `oci-archive:` / `docker-archive:` (tarballs), `dir:` (a source tree or rootfs), and `file:` (a single binary or archive).

Scan a repo checkout to capture what the lockfiles *declare*:

```bash
syft dir:. -o cyclonedx-json=repo-sbom.cdx.json
```

### Example 2 — Find vulnerabilities from the SBOM with Grype, and gate CI

```bash
# Scan the SBOM instead of re-analysing the image — fast and repeatable
grype sbom:./sbom.syft.json

# CI gate: only report issues that have a fix, fail on High or worse
grype sbom:./sbom.syft.json --only-fixed --fail-on high

# Machine-readable output for dashboards / PR comments
grype sbom:./sbom.syft.json -o sarif > grype.sarif
```

Suppress accepted risk explicitly in a checked-in `.grype.yaml` rather than with ad-hoc flags:

```yaml
# .grype.yaml
ignore:
  - vulnerability: CVE-2023-45853          # zlib minizip; we don't use minizip
    package:
      name: zlib
  - fix-state: wont-fix                    # vendor won't patch; tracked in SEC-142
```

A minimal GitHub Actions job:

```yaml
- uses: anchore/sbom-action@v0
  with:
    image: ghcr.io/acme/api:${{ github.sha }}
    format: cyclonedx-json
    output-file: sbom.cdx.json
- uses: anchore/scan-action@v6
  with:
    sbom: sbom.cdx.json
    fail-build: true
    severity-cutoff: high
    only-fixed: true
```

### Example 3 — Attach a signed SBOM attestation to the image

```bash
# Generate the SBOM and sign it as an in-toto attestation with Cosign
syft registry:ghcr.io/acme/api:1.4.2 -o spdx-json=sbom.spdx.json
cosign attest --key cosign.key \
  --type spdxjson --predicate sbom.spdx.json \
  ghcr.io/acme/api@sha256:<digest>

# Consumers (or an admission controller) verify and extract it later
cosign verify-attestation --key cosign.pub --type spdxjson \
  ghcr.io/acme/api@sha256:<digest> | jq -r '.payload' | base64 -d | jq '.predicate'
```

Now the SBOM travels with the image in the registry, and anyone can later answer "what's in this digest?" — or rescan it with an updated vuln DB — without pulling the image.

Bonus: convert between formats when a downstream tool is picky:

```bash
syft convert sbom.syft.json -o cyclonedx-xml=sbom.cdx.xml
```

---

## 4. Common pitfalls

1. **Default scope is "squashed".** Syft only catalogs what's visible in the final filesystem. A package installed in one layer and deleted in a later one won't appear — but it's still in the image's layers and still pullable. Use `--scope all-layers` when auditing what's physically present, not just what's reachable at runtime.

2. **Directory scans report *declared*, not *installed*, dependencies.** `syft dir:.` reads lockfiles and manifests; it doesn't know what your build actually pulled in, stripped, or vendored. Treat repo SBOMs as a complement to — not a replacement for — image SBOMs generated from the build output.

3. **Keep the syft-json SBOM as your source of truth.** SPDX and CycloneDX are lossy relative to Syft's native format (file metadata, locations, cataloger details). Store `syft-json` and convert to other formats on demand; Grype also gets better matching from it.

4. **SBOMs are tied to a digest, not a tag.** `:latest` or `:1.4` moves. Always generate and attach SBOMs against the immutable `@sha256:` digest, or your inventory will silently drift from reality.

5. **Stale vulnerability databases.** Grype downloads its DB and caches it; an old cache means missed CVEs. In CI, make sure the DB is updated (`grype db update`, or let it auto-update) and check `grype db status`. For air-gapped environments, mirror the DB and point `GRYPE_DB_UPDATE_URL` at your mirror — and monitor that the mirror refreshes.

6. **False positives from CPE matching.** For packages without precise ecosystem identifiers, Grype falls back to fuzzy CPE matching, which can flag the wrong product. Triage and record decisions in `.grype.yaml` with a reason, rather than raising the severity cutoff to make noise go away.

7. **Statically linked / stripped binaries are partly invisible.** Go binaries built with module info are cataloged well; Rust binaries need `cargo-auditable` to embed dependency data; stripped C/C++ binaries and copied-in vendored code are mostly opaque. If Syft reports a suspiciously small package list, that's a signal, not good news.

8. **"Zero vulns" ≠ secure.** `--only-fixed` is a pragmatic CI gate, but unfixed Criticals still exist in the image. Track them out-of-band (Dependency-Track, a weekly report) so they don't become invisible.

9. **Registry auth and the Docker daemon.** `syft <image>` may try the local daemon first. In CI, prefer the explicit `registry:` scheme and provide credentials via the standard Docker config (`~/.docker/config.json`) or `SYFT_REGISTRY_AUTH_*` env vars — it's faster and avoids "image not found locally" surprises.

---

**TL;DR:** Make `syft` a step in every image build, store the SBOM next to the image (ideally as a signed Cosign attestation), and run `grype` against the SBOM to gate on fixable High/Critical vulns. The next time a headline CVE drops, "are we affected?" becomes a query instead of a fire drill.
