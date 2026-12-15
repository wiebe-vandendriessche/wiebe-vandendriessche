---
title: "BikeHound"
date: 2026-10-08
description: "A self-hosted command-line tool that searches second-hand marketplaces every day for your stolen bike, with local photo matching and push notifications."
tags: ["python", "machine-learning", "docker", "self-hosted", "agentic-coding"]
categories: ["software-project"]
draft: false
featureimagecredit: "Wikimedia Commons"
---

{{< github repo="wiebe-vandendriessche/bikehound" showThumbnail=false >}}

{{<figure 
src="bikehound.svg" 
alt="BikeHound Logo"
 caption="Logo via [GitHub](https://github.com/wiebe-vandendriessche/bikehound/blob/main/img/icon.svg)"
 class="w-36 mx-auto"
>}}

My bike was stolen, so I built a tool to look for it. It was also a good excuse to experiment with agentic coding.

BikeHound searches second-hand marketplaces in Belgium and the Netherlands once a day. Every listing is compared with photos of the bike using a [SigLIP 2](https://huggingface.co/google/siglip2-base-patch16-224) image model that runs locally, combined with keywords such as the brand and model. That way it can recognise a bike even when the listing says almost nothing. When a listing looks like a match, it sends a push notification through [ntfy](https://ntfy.sh/) with the photo and a link.

*The bike photos in the screenshot at the top of this page come from [Wikimedia Commons](https://commons.wikimedia.org/) (CC0 or public domain).*
