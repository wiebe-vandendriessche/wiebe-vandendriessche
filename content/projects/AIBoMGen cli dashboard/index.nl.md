---
title: "AIBoMGen CLI Dashboard"
date: 2026-04-21
weight: 3
description: "Een browserdashboard voor AIBoMGen CLI: CycloneDX AIBOMs genereren, valideren, scoren en samenvoegen met de CLI als WebAssembly, zonder backend."
tags: ["go", "typescript", "react", "vite", "webassembly", "aibom", "cyclonedx"]
categories: ["software-project"]
draft: false
---

{{< github repo="CRA-tools/AIBoMGen-cli-dashboard" showThumbnail=false >}}

Webdashboard voor de AIBoMGen CLI dat volledig in de browser draait: [probeer het online](https://cra-tools.github.io/aibomgen-cli-dashboard/). De Go-bibliotheek van de CLI is gecompileerd naar [WebAssembly](https://webassembly.org/) en wordt gebruikt vanuit een [React](https://react.dev/)-frontend. Er is dus geen backend en BOM-bestanden verlaten je computer nooit. Biedt een interactieve interface om [CycloneDX](https://cyclonedx.org/) AI Bills of Materials te genereren voor Hugging Face-modellen, hun volledigheid te controleren, ze te valideren, ze samen te voegen met een bestaande SBOM en te scannen op kwetsbaarheden. Ontworpen als showcase van het [CRACY-project](https://cra-cy.eu/) om de generatie van AI/ML-[SBOMs](https://www.ntia.gov/sbom) toegankelijk te maken via een gebruiksvriendelijke UI.
