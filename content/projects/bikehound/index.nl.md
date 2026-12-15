---
title: "BikeHound"
date: 2026-10-08
description: "Een self-hosted commandlinetool die elke dag tweedehandsmarktplaatsen doorzoekt naar je gestolen fiets, met lokale fotovergelijking en pushmeldingen."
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

Mijn fiets werd gestolen, dus bouwde ik een tool om hem te zoeken. Het was meteen ook een goed excuus om te experimenteren met agentic coding.

BikeHound doorzoekt een keer per dag tweedehandsmarktplaatsen in Belgi&euml; en Nederland. Elk zoekertje wordt vergeleken met foto's van de fiets via een [SigLIP 2](https://huggingface.co/google/siglip2-base-patch16-224)-beeldmodel dat lokaal draait, gecombineerd met trefwoorden zoals het merk en het model. Zo kan het een fiets herkennen, zelfs als het zoekertje bijna niets vermeldt. Lijkt een zoekertje een match, dan stuurt het via [ntfy](https://ntfy.sh/) een pushmelding met de foto en een link.

*De fietsfoto's in de screenshot bovenaan deze pagina komen van [Wikimedia Commons](https://commons.wikimedia.org/) (CC0 of publiek domein).*
