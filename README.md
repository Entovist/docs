# Entovist Legal Documents

This repository contains the legal documents for Entovist, a software product operated by **Mahdi Ghorban Pour - Digitexia**.

## Current Documents

| Document | English Markdown | English PDF | German Markdown | German PDF | History |
| -------- | ---------------- | ----------- | --------------- | ---------- | ------- |
| Terms of Service / Nutzungsbedingungen (1.2.0) | [Read](en/terms-of-service/Entovist-Terms-of-Service.md) | [Download](en/terms-of-service/Entovist-Terms-of-Service.pdf) | [Lesen](de/terms-of-service/Entovist-Terms-of-Service.md) | [Herunterladen](de/terms-of-service/Entovist-Terms-of-Service.pdf) | [History](terms-of-service/CHANGELOG.md) |
| Privacy Policy / Datenschutzerklärung (1.3.0) | [Read](en/privacy-policy/Entovist-Privacy-Policy.md) | [Download](en/privacy-policy/Entovist-Privacy-Policy.pdf) | [Lesen](de/privacy-policy/Entovist-Privacy-Policy.md) | [Herunterladen](de/privacy-policy/Entovist-Privacy-Policy.pdf) | [History](privacy-policy/CHANGELOG.md) |
| Data Processing Agreement / AVV (1.2.0) | [Read](en/dpa/Entovist-DPA.md) | [Download](en/dpa/Entovist-DPA.pdf) | [Lesen](de/dpa/Entovist-DPA.md) | [Herunterladen](de/dpa/Entovist-DPA.pdf) | [History](dpa/CHANGELOG.md) |

## Repository Structure

Current documents are published under `en/<document>/` and `de/<document>/`. The existing `<document>/` paths remain available for English links already in use. Each language directory contains:

- An unversioned canonical file representing the current published version
- A generated PDF matching the canonical Markdown document
- An `archive/` directory containing immutable Markdown and PDF snapshots of released versions

```text
<language>/<document>/
├── Entovist-<Document>.md
├── Entovist-<Document>.pdf
└── archive/
    ├── Entovist-<Document>-v1.0.0.md
    └── Entovist-<Document>-v1.0.0.pdf
```

The original `<document>/CHANGELOG.md` files contain release history and versioning policy. The unversioned filenames provide stable publication targets. Versioned archive files preserve the exact content and generated PDF of each release. The `en/` archive mirrors all existing English releases; the `de/` archive starts with the translations of the current releases. The German texts retain the English releases' version numbers and effective dates because no substantive terms were changed.

The legal documents are currently hosted at `legal-docs.entovist.com` (see `CNAME`). For website links, use `/en/terms-of-service/Entovist-Terms-of-Service.html`, `/de/terms-of-service/Entovist-Terms-of-Service.html`, and the corresponding paths under `privacy-policy` and `dpa`. PDF links use the same path with `.pdf`. German document and navigation links to the product website use `https://entovist.de`; English links use `https://entovist.com`.

## Building PDFs

PDFs are generated from Markdown using the shared stylesheet at `assets/pdf.css`. The build requires Node.js with npm and Microsoft Edge, or another Chromium-compatible browser specified through `PDF_BROWSER`. Renderer versions are pinned in `package-lock.json`.

Install the build dependencies:

```powershell
npm ci
```

Build all documents:

```powershell
./scripts/build-pdfs.ps1
```

Build one document:

```powershell
./scripts/build-pdfs.ps1 -Document privacy-policy
```

The script reads the title and version from each document's YAML metadata and places them in a language-specific footer. It builds the existing English paths, synchronizes their current files and immutable archive into `en/`, and builds the German files from `de/`. If the corresponding Markdown snapshot does not exist, it creates one. If an archived snapshot exists but differs from the canonical document, the build fails and requires a version increment. Existing archived PDFs are never regenerated or overwritten.

## Release Process

1. Prepare and review the change in the unversioned canonical document. English source files remain at the existing `<document>/` paths; German source files are under `de/<document>/`.
2. Update its version, effective date, last-updated date, and status metadata.
3. Run `./scripts/build-pdfs.ps1` to create the Markdown snapshot and generate the canonical and archived PDFs.
4. Add the release to the document's changelog and link both archived formats. For translated releases, identify the languages available.
5. Verify that the canonical and archived Markdown files are byte-identical and that the canonical and archived PDFs are byte-identical.
6. Commit the release without modifying any previously archived version.

## Archive Policy

Files under an `archive/` directory are immutable release records. Corrections require a new document version and new Markdown and PDF snapshots; an existing archived file must not be edited, regenerated, or replaced.
