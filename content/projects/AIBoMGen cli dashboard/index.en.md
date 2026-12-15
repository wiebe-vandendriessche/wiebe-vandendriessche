---
title: "AIBoMGen CLI Dashboard"
date: 2026-04-21
weight: 3
description: "A browser dashboard for AIBoMGen CLI: generate, validate, score, and merge CycloneDX AIBOMs with the CLI running as WebAssembly, without a backend."
tags: ["go", "typescript", "react", "vite", "webassembly", "aibom", "cyclonedx"]
categories: ["software-project"]
draft: false
---

{{< github repo="CRA-tools/AIBoMGen-cli-dashboard" showThumbnail=false >}}

Web dashboard for the AIBoMGen CLI that runs fully in the browser: [try it online](https://cra-tools.github.io/aibomgen-cli-dashboard/). The CLI's Go library is compiled to [WebAssembly](https://webassembly.org/) and used from a [React](https://react.dev/) frontend, so there is no backend and BOM files never leave your machine. Provides an interactive interface to generate [CycloneDX](https://cyclonedx.org/) AI Bills of Materials for Hugging Face models, check their completeness, validate them, merge them with an existing SBOM, and scan for vulnerabilities. Designed as a [CRACY Project](https://cra-cy.eu/) showcase for making AI/ML [SBOM](https://www.ntia.gov/sbom) generation accessible through a user-friendly UI.
