---
title: "ReoVault"
date: 2026-11-23
description: "Een self-hosted tool die SD-kaarten van Reolink-camera's back-upt naar versleutelde restic-repositories op een lokale schijf, Nextcloud, OneDrive, S3 en meer."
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

Reolink-camera's nemen op naar een SD-kaart en overschrijven de oudste beelden zodra de kaart vol is. Ik bouwde ReoVault om elke clip van de kaart te kopi&euml;ren voor dat gebeurt, naar een versleutelde [restic](https://restic.net/)-repository. Back-ups kunnen naar meerdere bestemmingen tegelijk: een lokale schijf, Nextcloud, OneDrive, S3 of eender wat [rclone](https://rclone.org/) ondersteunt. De beelden blijven te herstellen met gewone restic, ook zonder ReoVault.

Het draait als [Docker](https://www.docker.com/)-container met een Python-backend en een [Svelte](https://svelte.dev/)-dashboard om back-ups op te volgen, beelden te doorzoeken en te downloaden, en camera's en bestemmingen te beheren. Het stuurt meldingen wanneer back-ups blijven mislukken of wanneer clips bijna overschreven worden. Bekijk de [documentatie](https://wiebe-vandendriessche.github.io/reovault/) om te starten. ReoVault is een onofficieel project en is niet verbonden aan Reolink.
