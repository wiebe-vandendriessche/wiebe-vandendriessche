---
title: "AIBoMGen CLI Action"
date: 2026-04-21
weight: 2
description: "A GitHub Action that generates, validates, merges and scans CycloneDX AIBOMs for the Hugging Face models in a repository, using AIBoMGen CLI."
tags: ["typescript", "github-actions", "aibom", "cyclonedx", "hugging-face", "ci-cd", "security"]
categories: ["software-project"]
draft: false
---

{{< github repo="CRA-tools/AIBoMGen-cli-action" showThumbnail=false >}}

GitHub Action wrapper around the AIBoMGen CLI for CI/CD pipelines. Enables automated generation, validation, and vulnerability scanning of [CycloneDX](https://cyclonedx.org/) AIBOMs during builds, and merges them into an SBOM from any generator. Strict validation can fail the build on invalid AIBOMs or severe findings, and the CLI download is verified with [Sigstore](https://www.sigstore.dev/) before it runs. Created in the context of the [CRACY Project](https://cra-cy.eu/) to make AI/ML supply chain transparency accessible to SMEs without requiring manual tooling.
