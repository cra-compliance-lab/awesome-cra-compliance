# CRA Tools

> Open-source and commercial tools that help with CRA obligations, mainly the SBOM and vulnerability-handling requirements of Annex I Part II. Part of [Awesome CRA Compliance](README.md).

Listing a tool is not an endorsement, and no tool by itself makes a product compliant. Requirement identifiers such as `[PRE-7-RQ-04]` refer to the table in the README section [SBOM & Transparency](README.md#sbom--transparency), which paraphrases the public enquiry draft of prEN 40000-1-3.

## Contents

- [SBOM Generation (Open Source)](#sbom-generation-open-source)
- [Cryptographic Bill of Materials (CBOM)](#cryptographic-bill-of-materials-cbom)
- [Validation and Quality Scoring](#validation-and-quality-scoring)
- [Vulnerability Analysis and Disclosure](#vulnerability-analysis-and-disclosure)
- [Firmware and Binary Analysis (IoT / Embedded)](#firmware-and-binary-analysis-iot--embedded)
- [Commercial SCA / SBOM Platforms](#commercial-sca--sbom-platforms)
- [Contributing](#contributing)

---

## SBOM Generation (Open Source)

- [cdxgen](https://github.com/CycloneDX/cdxgen) - Fast multi-language CycloneDX SBOM generator with monorepo and reachability support. *Apache-2.0.*
- [CycloneDX build plugins](https://github.com/CycloneDX) - Native build-time SBOM generators for Maven, Gradle, npm, Python, .NET, Go, Rust, and PHP. *Open-source; highest-fidelity Build SBOMs per BSI TR-03183-2.*
- [Microsoft sbom-tool](https://github.com/microsoft/sbom-tool) - Enterprise SPDX 2.2 / 3.0 generator using Microsoft Component Detection libraries. *MIT.*
- [OSS Review Toolkit (ORT)](https://github.com/oss-review-toolkit/ort) - End-to-end analyse-scan-report pipeline for SBOM and licence compliance, used across automotive and telecom. *Apache-2.0.*
- [Syft](https://github.com/anchore/syft) - Multi-ecosystem SBOM generator for source, containers, and filesystems, outputting SPDX and CycloneDX. *Apache-2.0.*
- [Tern](https://github.com/tern-tools/tern) - Deep container-layer analyser for Dockerfile-based images, hosted by the Linux Foundation. *BSD-2-Clause.*
- [Trivy](https://github.com/aquasecurity/trivy) - Container and filesystem SBOM generator combined with a vulnerability scanner in one binary. *Apache-2.0.*
- [Yocto Project SPDX generation](https://docs.yoctoproject.org/dev/dev-manual/sbom.html) - Native SPDX SBOM output for embedded and IoT builds using the Yocto/OpenEmbedded framework. *Open-source.*
- [CRANE](https://github.com/cra-norm-engine/crane) - Open-source CRA compliance evidence engine that evaluates SBOMs and related artefacts against machine-readable CRA requirements and produces structured compliance evidence. *AGPL-3.0.*

## Cryptographic Bill of Materials (CBOM)

A CBOM is a CycloneDX document describing cryptographic assets rather than software components. It does **not** satisfy `[PRE-7-RQ-01]`, which is about inventorying every software component, and none of these tools replace an SBOM generator. They address the separate question of which cryptographic algorithms a product actually uses — relevant to CRA Annex I Part I security-by-design obligations, and to the migration deadlines set by NIST IR 8547 (deprecated after 2030, disallowed after 2035) that will outlive most products now being placed on the EU market.

- [CBOMkit](https://github.com/cbomkit/cbomkit) - Toolset for generating, storing and viewing CycloneDX Cryptography Bills of Materials, including a scanning service and a web viewer. *Apache-2.0.*
- [PQC Readiness Scan](https://github.com/johnInarti/pqc-readiness-action) - GitHub Action that statically scans a repository for quantum-vulnerable cryptography and emits a CycloneDX 1.6 CBOM plus SARIF for code scanning. Being a static scan it is evidence to start from and explicitly not a proof of absence; it records its own coverage limits inside the document. *Apache-2.0.*
- [sonar-cryptography](https://github.com/cbomkit/sonar-cryptography) - SonarQube plugin that detects cryptographic assets during static analysis and generates a CBOM from them. *Apache-2.0.*

## Validation and Quality Scoring

- [bomber](https://github.com/devops-kung-fu/bomber) - SBOM vulnerability scanner with pluggable data-provider backends. *Apache-2.0.*
- [cra-sbom-evidence](https://github.com/plusultra-tools/cra-sbom-evidence) - CRA Annex I Part II (1) preflight: scores a CycloneDX/SPDX SBOM against BSI TR-03183-2 mandatory fields and emits an Article 14 evidence bundle. *MIT.*
- [CycloneDX CLI](https://github.com/CycloneDX/cyclonedx-cli) - Schema validation, format conversion, and SBOM merge/diff operations. *Apache-2.0.*
- [ntia-conformance-checker](https://github.com/spdx/ntia-conformance-checker) - Automated NTIA Minimum Elements verification for SPDX SBOMs. *Apache-2.0.*
- [sbomqs](https://github.com/interlynk-io/sbomqs) - Quality and compliance scorer with built-in profiles for BSI TR-03183-2, NTIA Minimum Elements, FSCT v3, and OpenChain Telco. *Apache-2.0.*
- [sbom-tools](https://github.com/sbom-tool/sbom-tools) - Semantic SBOM/CBOM diff and scoring tool with CRA, NTIA, and NIST SSDF profiles plus VEX state tracking. *MIT.*
- [SPDX Tools](https://github.com/spdx/tools) - Reference SPDX validator, converter, and model toolkit. *Apache-2.0.*

## Vulnerability Analysis and Disclosure

- [Cosign (sigstore)](https://github.com/sigstore/cosign) - Signs and attests SBOMs and attaches them to OCI artifacts for supply-chain integrity. *Apache-2.0.*
- [Dependency-Track (OWASP)](https://github.com/DependencyTrack/dependency-track) - Continuous SBOM-based component analysis platform with policy engine and VEX support. *Apache-2.0.*
- [eu-cra-sbom-guard](https://github.com/kewenzhong/eu-cra-sbom-guard) - GitHub Action that generates CycloneDX 1.5 SBOMs and RFC 9116 security.txt templates from repository manifests while correlating OSV advisories against the CISA KEV catalogue for CRA Art. 14 actively exploited vulnerability gating. *MIT.*
- [Grype](https://github.com/anchore/grype) - CVE scanner that consumes CycloneDX and SPDX SBOMs. *Apache-2.0.*
- [ReARM](https://github.com/relizaio/rearm) - Governance Platform for releases, SBOMs, VeX, VDR documents with Transparency Exchange API support. *AGPL-3.0-only.*
- [Sapper](https://github.com/Perruer/sapper) - Builds one dependency graph from the CycloneDX and SPDX SBOMs of all products and OSV advisories, and reports which products each vulnerability reaches, with actively exploited ones (CISA KEV) first and OpenVEX statements applied. Supports the vulnerability-handling requirements of Annex I Part II and triage for Art. 14 reporting of actively exploited vulnerabilities. *Apache-2.0.*
- [Secvisogram](https://github.com/secvisogram/secvisogram) - CSAF v2.0 advisory editor mapping to prEN 40000-1-3 `[RLS-2-RQ-03-RE]`; maintained with BSI involvement. *MIT.*

## Firmware and Binary Analysis (IoT / Embedded)

- [Binwalk](https://github.com/ReFirmLabs/binwalk) - Firmware extraction and filesystem-layer analysis tool. *MIT.*
- [EMBA](https://github.com/e-m-b-a/emba) - Automated embedded-firmware security analyser with component identification and CVE matching. *GPL-3.0.*
- [FACT (Fraunhofer FKIE)](https://github.com/fkie-cad/FACT_core) - Firmware Analysis and Comparison Tool used by BSI and European CERTs. *GPL-3.0.*
- [ScanCode Toolkit (nexB)](https://github.com/nexB/scancode-toolkit) - Licence and origin detection for binary and source trees. *Apache-2.0.*

## Commercial SCA / SBOM Platforms

- [Ashrigg Inspect](https://ashrigg.com/inspect) - Command-line tool that writes CycloneDX and SPDX SBOMs, checks them against BSI TR-03183-2, signs them, applies VEX statements, and re-checks the SBOMs of shipped releases for new and actively exploited vulnerabilities. Relevant to the SBOM and vulnerability-handling requirements in Annex I. *Commercial.*
- [Black Duck (Synopsys)](https://www.synopsys.com/software-integrity.html) - Binary-code fingerprinting and snippet detection, common in automotive and medical compliance programmes. *Commercial.*
- [CRACI](https://craci.com/build-time-sboms) - Managed GitHub Actions runners that record the dependencies each build pulls in and produce a CycloneDX or SPDX SBOM per job, then track vulnerabilities in what shipped. Relevant to the SBOM and vulnerability-handling requirements in Annex I. *Commercial.*
- [CRAPilot](https://crapilot.dpdns.org) - Web platform that classifies product scope under Regulation (EU) 2024/2847, archives release CycloneDX 1.5 SBOMs for 10 years, tracks CISA KEV actively exploited vulnerabilities with VEX triage, and drafts Art. 14 ENISA notifications and Annex V/VII artefacts. *Commercial.*
- [FOSSA](https://fossa.com/) - Software composition analysis combining licence compliance with SBOM generation. *Commercial.*
- [Insignary Clarity](https://www.insignary.com/) - Binary-level fingerprinting without source-code access. *Commercial.*
- [Mend](https://www.mend.io/) - Binary hash matching, policy engine, and vulnerability management. *Commercial.*
- [Snyk](https://snyk.io/) - Developer-centric SCA with SBOM export and vulnerability detection. *Commercial.*

---

## Contributing

To add a tool, read [CONTRIBUTING.md](CONTRIBUTING.md) and open a pull request against this file. Keep entries in alphabetical order within each section and state the licence or *Commercial*.
