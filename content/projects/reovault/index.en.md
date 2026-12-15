---
title: "ReoVault"
date: 2026-11-23
description: "A self-hosted tool that backs up Reolink camera SD cards to encrypted restic repositories on a local disk, Nextcloud, OneDrive, S3 and more."
tags: ["python", "svelte", "typescript", "docker", "self-hosted"]
categories: ["software-project"]
draft: false
---

{{< github repo="wiebe-vandendriessche/reovault" showThumbnail=false >}}

{{<figure 
src="reovault-light.svg" 
alt="ReoVault Logo"
 caption="Logo via [GitHub](https://github.com/wiebe-vandendriessche/reovault/blob/main/dashboard/static/icons/wordmark-light.svg)"
 class="w-80 mx-auto"
 figureClass="dark:hidden"
>}}

{{<figure 
src="reovault-dark.svg" 
alt="ReoVault Logo"
 caption="Logo via [GitHub](https://github.com/wiebe-vandendriessche/reovault/blob/main/dashboard/static/icons/wordmark-dark.svg)"
 class="w-80 mx-auto"
 figureClass="hidden dark:block"
>}}

Reolink cameras record to an SD card and overwrite the oldest footage when the card is full. I built ReoVault to copy every clip off the card before that happens, into an encrypted [restic](https://restic.net/) repository. Backups can go to several destinations at once: a local disk, Nextcloud, OneDrive, S3, or anything else [rclone](https://rclone.org/) supports. The footage stays restorable with plain restic, even without ReoVault.

It runs as a [Docker](https://www.docker.com/) container with a Python backend and a [Svelte](https://svelte.dev/) dashboard to follow backups, browse and download footage, and manage cameras and destinations. It sends alerts when backups keep failing or when clips are about to be overwritten. See the [documentation](https://wiebe-vandendriessche.github.io/reovault/) to get started. ReoVault is an unofficial project and is not affiliated with Reolink.
