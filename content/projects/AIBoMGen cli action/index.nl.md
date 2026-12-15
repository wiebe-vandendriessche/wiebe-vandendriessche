---
title: "AIBoMGen CLI Action"
date: 2026-04-21
weight: 2
description: "Een GitHub Action die met AIBoMGen CLI CycloneDX AIBOMs genereert, valideert, samenvoegt en scant voor de Hugging Face-modellen in een repository."
tags: ["typescript", "github-actions", "aibom", "cyclonedx", "hugging-face", "ci-cd", "security"]
categories: ["software-project"]
draft: false
---

{{< github repo="CRA-tools/AIBoMGen-cli-action" showThumbnail=false >}}

GitHub Action-wrapper rond de AIBoMGen CLI voor CI/CD-pipelines. Maakt het mogelijk om [CycloneDX](https://cyclonedx.org/) AIBOMs tijdens builds automatisch te genereren, te valideren en te scannen op kwetsbaarheden, en voegt ze samen met een SBOM uit eender welke generator. Strikte validatie kan de build laten falen bij ongeldige AIBOMs of ernstige bevindingen, en de download van de CLI wordt met [Sigstore](https://www.sigstore.dev/) geverifieerd voor hij wordt uitgevoerd. Ontwikkeld in het kader van het [CRACY-project](https://cra-cy.eu/) om transparantie in de AI/ML-supply chain toegankelijk te maken voor kmo's, zonder dat daar manuele tooling voor nodig is.
