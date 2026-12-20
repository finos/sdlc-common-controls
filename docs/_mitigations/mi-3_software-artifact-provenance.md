---
sequence: 3
version: "1.0"
title: Software Artifact Provenance
layout: mitigation
doc-status: Working-Group-Approved
type: PREV
phase: BUILD
nist-sp-800-53r5_references:
  - sa-10  # SA-10 Developer Configuration Management
  - sa-11  # SA-11 Developer Testing And Evaluation
  - cm-3   # CM-3 Configuration Change Control
  - si-7   # SI-7 Software, Firmware, And Information Integrity
  - au-10  # AU-10 Non-repudiation
mitigates:
  - ri-1   # Insider Threat
  - ri-9   # Environment Breach
  - ri-10  # Dependency and Transitive Supply Chain Compromise
  - ri-11  # Build Toolchain and Service Supply Chain Compromise
related_mitigations:
  - mi-2  # Content Addressable Identities
  - mi-1  # Peer Source Code Review
---
## Summary

Internally built software artifacts have known and verifiable provenance, establishing a documented chain of custody from source code commit through build and into deployment.

## Description

Software artifact provenance answers the question "where did this artifact come from?" for any artifact at any time. Provenance records are created at build time and capture the source commit, repository state, build environment details, build log references, and the resulting artifact identity. These records are immutable once written and stored in a tamper-evident system that prevents retroactive modification.

By linking the cryptographic identity of an artifact (from content addressable identities) to its source and build metadata, software artifact provenance ensures that only artifacts built from known source code through an authorised build process.

## Requirements

* Each artifact MUST be traceable back to a specific source code commit, build process, and build environment
* Each artifact MUST be produced by an authorised build process
* Provenance records MUST be created at build time and be immutable once written
* Provenance records MUST include:
  * Cryptographic identity of the output artifact
  * Source commit reference
  * Sufficient build environment context to support traceability, for example:
    * Build system URL
    * Build log reference
    * Builder identity
    * Build tool versions
    * Timestamp

## Examples & Commentary

* No artifact should be deployed to production without a corresponding provenance record
* Use a dedicated provenance store or attestation service to maintain build records independently of the CI/CD system
* Implement deployment gates that verify an artifact has a valid provenance record before allowing promotion to production environments
* Distinguish between human-friendly identifiers (semantic versioning, commit references) for navigation and cryptographic hashes for security and compliance purposes
* Where human-readable identifiers are used, they should ideally be mapped to their corresponding cryptographic identities in an immutable way, such that the mapping itself cannot be altered or reassigned after the fact

## Links

- [SLSA: Supply-chain Levels for Software Artifacts](https://slsa.dev/spec/v1.0/)
- [SLSA Provenance specification](https://slsa.dev/spec/v1.0/provenance)
- [in-toto: A framework to secure the integrity of software supply chains](https://in-toto.io/)
- [in-toto Attestation Framework](https://github.com/in-toto/attestation)
- [NIST SSDF SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final) (PS.2, PS.3)
