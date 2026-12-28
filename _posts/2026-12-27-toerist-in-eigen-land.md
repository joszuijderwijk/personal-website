---
layout: post
title: "Toerist in eigen land"
date: 2026-12-26
description: Een site die laat zien hoeveel van Nederland je nou echt gezien hebt.
categories: software
tags:
- maps
- website
- dutch
giscus_comments: true
thumbnail: assets/img/toerist-thumb.png
published: true
---
{% include figure.liquid loading="eager" path="assets/img/toerist-header.png" class="img-fluid rounded z-depth-1" %}
[![Static Badge](https://img.shields.io/badge/github-toeristineigenland-blue?logo=github)](https://github.com/joszuijderwijk/toeristineigenland) [![Live Demo](https://img.shields.io/badge/live-demo-brightgreen)](https://toerist.joszuijderwijk.nl)


Nederland is een schitterend land met een grote verscheidenheid aan streken en bijbehorende culturen (en accenten). Dat heb ik tijdens corona eens te meer herontdekt, toen fietstochtjes in de buurt soelaas boden tegen de muren die thuis op je af kwamen. Zelf kom ik uit het "hartsie" van het land, wat het des te makkelijker maakt om met een grotere actieradius per spoor eropuit te trekken. En vergis u niet: zelfs de wat minder florissante stukken zijn een bezoekje waard (zie [Treurtrips](https://uitgeverijzoetzuur.nl/treurtrips/)).

Zelf tel ik een bezoek als ik er ook in ieder geval even gestopt ben, een kop koffie heb gedronken of er een of andere actieve herinnering aan heb. Om dat bij te kunnen houden heb ik een tooltje gevibecoded: *Toerist in eigen land*, waarop je elke gemeente aan kan tikken waar je bent geweest. Persoonlijk scoor ik **126/342**.

Om te beginnen beantwoord je vier vragen. Je vult in waar je hebt gewoond en vinkt met één tik alles in de buurt aan. Daarna volgen de grotere steden en de klassiekers, zoals de Waddeneilanden en de Efteling. Wat er dan nog mist, kun je zelf aanklikken op de kaart.

---
Zo ziet dat er op je telefoon uit, met voorbeelddata. Links staat de kaart, rechts wat er allemaal te doen is:

<div class="row mt-3">
    <div class="col-sm-6 mt-3 mt-md-0" style="width:50%;">
        {% include figure.liquid path="assets/img/toerist-screenshot-1.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0" style="width:50%;">
        {% include figure.liquid path="assets/img/toerist-screenshot-2.png" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>


### Wat kan het?
Voor je naar een uithoek afreist, is het aan te bevelen om te kijken wat er al dan niet te doen is. Daarom staan er ruim 1500 highlights in verdeeld over alle gemeenten: cultuur, natuur en streekgerechten (bijv. de eierbal). Bij elke gemeente staat er een link naar Wikipedia voor nadere verdieping. Om helemaal in de stemming te komen staan er ook links naar muziek die verbonden zijn met de plek (bijv. Spinvis bij Nieuwegein).

Je kunt ook kaarten met die van anderen vergelijken. Je nodigt iemand uit met een link, diegene legt zijn eigen kaart ernaast en de app laat zien welke plekken nog openstaan. Handig als je een weekendje weg wil.

Verder kan de site:

* Bekijk per jaar waar je was en voeg notities toe.
* Laad je Google Maps-tijdlijn lokaal (!) in je browser.
* Streep bijvoorbeeld de Elf Steden of Hanzesteden af. Een hele provincie vol? Dan komt de vlag op je kaart (Noord-Brabant heeft er trouwens 56).

Je kunt beginnen zonder account. Wil je je kaart ook op een ander apparaat openen, dan maak je alsnog een account een en gaat alles automatisch mee. Een e-mailadres hoef je niet op te geven.

### Onder de motorkap

Een paar technische keuzes:

* De site werkt met één JSON-bestand van ~140 kB, dat bovendien via pull requests te verbeteren is.
* De lijst met highlights is oorspronkelijk met AI (met toegang tot internet) opgesteld en daarna handmatig nagelopen.
* Gemeenten linken via Wikidata-nummers, zodat je altijd bij het juiste Bergen of Laren uitkomt, en muziek opent via een gewone link in plaats van een ingebouwde speler, zodat er geen scripts van derden laden.
* Je browser berekent lokaal in welke gemeente je staat (Ik ben er nu) en tekent regio's zoals de Veluwe zelf op basis van gemeentelijsten.


### Installeren met Docker

Je kunt de site in plaats van [mijn versie](https://toerist.joszuijderwijk.nl/) te gebruiken ook zelf hosten. Een aparte database hoef je niet in te richten, want alles staat in één SQLite-bestand. Laat een domein naar je server wijzen en draai:

```bash
git clone https://github.com/joszuijderwijk/toeristineigenland.git
cd toeristineigenland
cp .env.example .env   # vul bij SITE je domein in
docker compose --profile https up -d --build
```

Zie voor meer details de [README](https://github.com/joszuijderwijk/toeristineigenland).

---
Als ik de 342/342 heb gehaald zal ik daarvan plichtsgetrouw melding maken, maar dat zal voorlopig nog wel even duren.
