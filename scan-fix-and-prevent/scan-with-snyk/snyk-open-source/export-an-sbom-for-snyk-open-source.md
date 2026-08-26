# Export an SBOM for Snyk Open Source

Snyk Open Source can generate a Software Bill of Materials (SBOM) as part of a `snyk test` scan. When you add the `--sbom-export` flag, Snyk writes a [CycloneDX](https://cyclonedx.org/) 1.4 JSON file alongside the vulnerability results, so you get a single, authoritative artifact that combines dependency enumeration with vulnerability context.

Because the SBOM reflects the exact dependency tree that Snyk analyzed, it stays consistent with the vulnerability report. This removes the need to run a separate SBOM tool and reconcile its output with your Snyk results.

## Prerequisites

To export an SBOM, you need:

* The [Snyk CLI](../../../developer-tools/snyk-cli/install-the-snyk-cli/) v1.x or later
* An authenticated machine. [Authenticate](../../../developer-tools/snyk-cli/authenticate-to-use-the-cli.md) with `snyk auth`
* A project in a [supported language or package manager](https://docs.snyk.io/supported-languages-package-managers-and-frameworks): npm, Maven, Gradle, pip, or Go modules

## What the SBOM contains

The exported CycloneDX 1.4 JSON file includes:

* All direct and transitive dependencies discovered during the scan
* Component metadata: name, version, package URL (purl), and license where available
* Vulnerability references that link each affected component to its Snyk issue ID
* Snyk scan metadata: project name, organization, scan timestamp, and CLI version

## Export an SBOM

Add the `--sbom-export=<path>` flag to `snyk test`. Snyk writes the CycloneDX JSON file to the path you specify after the scan completes:

```bash
snyk test --sbom-export=sbom.json
```

The flag is additive. Existing scan output, exit codes, and integrations are unaffected when you export an SBOM.

Snyk writes the SBOM file even when the scan finds vulnerabilities and exits with a non-zero exit code. If the path you provide is not writable, `snyk test` exits with an error message.

## Use the SBOM export in CI/CD

You can export an SBOM as part of an existing pipeline by adding the `--sbom-export` flag to the `snyk test` step, then archiving the resulting file as a build artifact.

[ACTION REQUIRED: add CI/CD pipeline examples for GitHub Actions and GitLab CI, per the PRD documentation requirements. The source PRD requires at least one CI/CD usage example but does not provide the pipeline configuration.]

## Snyk SBOM compared with third-party SBOM tools

A third-party SBOM tool, such as Syft or the CycloneDX CLI, enumerates dependencies independently of your vulnerability scan, so you must reconcile its output with your Snyk results manually. The Snyk SBOM export reflects the exact dependency tree that Snyk analyzed and links affected components to their Snyk issue IDs, so the SBOM and the vulnerability report stay consistent.

## Next steps

* [Scan open-source libraries and licenses](scan-open-source-libraries-and-licenses/)
* [Manage vulnerabilities](manage-vulnerabilities/)
