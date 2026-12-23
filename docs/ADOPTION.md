# Adopting CULA

[Agreement](../CULA.md) · [Notice template](../templates/NOTICE.md) · [Test cases](CASES.md)

## Establish authority

Check the authors, employment agreements, prior grants, imported assets, dependency terms and any rights needed from contributors. Keep evidence for each release. A separate license for your own material cannot remove rights already granted or absorb another party’s code. An old GPL grant can continue to authorize distribution of earlier copies.

## Identify the licensed material

Keep the agreement intact. Name the actual licensor, covered release, directories, exceptions, commercial contact and contribution channel in a separate notice. Where terms vary, use file-level notices and an inventory. A project name by itself may not identify a legal person.

For an eligible source file, a comment in the language's usual syntax can contain the following line.

```text
SPDX-License-Identifier: LicenseRef-CULA-1.0-rc.1
```

The identifier is local. Supply the corresponding text in your license inventory. When generating an SPDX 2.x document, include the matching extracted licensing information. Avoid tagging third-party files. GitHub may display a custom license as unrecognized. Do not substitute a different standard license just to obtain a badge.

## Give users a real choice

Make the terms available to read, save and decline before the action that records acceptance. Use a separate, affirmative acceptance step where needed. A silent enterprise rollout should rely on a documented decision by someone with authority, scoped to the relevant version. A command-line switch alone cannot establish that authority.

Keep a minimal record of the applicable agreement, language, covered build, authority and date where appropriate. Review material changes before upgrades. Avoid unnecessary personal information or remote telemetry.

## Handle third parties independently

Provide applicable supplier terms and notices, review redistribution rights for the exact artifacts, and meet any separate consent duties. Listing a supplier alone does not satisfy its terms. Review source, binaries, installer payloads and externally downloaded components separately.

## Contributions and sales

A fork permission is not an inbound commercial license. Decide before merging whether you have sufficient rights. The optional [contributor template](../templates/CLA.md) is separate from end-user acceptance. Resolve corporate authority, third-party material, patents and local execution requirements. Record the exact scope of each assent privately.

A written commercial grant should identify the customer, provider, allowed activities, territories, term, deployment limits if any, fees, redistribution and sublicensing scope, support, data handling, termination and transition rights. The agreement does not set a default price.

## Publishing this repository

For the agreement repository itself, keep the root LICENSE and CULA.md together. Publish the extracted repository contents at the GitHub repository root. The suggested repository name is `cula-license`. Tag this draft `v1.0-rc.1` if you decide to publish it. Never silently replace a published text under the same version. A later stable version needs its own text, metadata and review.
