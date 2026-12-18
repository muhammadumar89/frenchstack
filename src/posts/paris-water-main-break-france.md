---
title: One main breaks, two networks stop: French sovereign AI for a city's water and rail
seo_title: French Sovereign AI for City Water and Rail Networks
subtitle: On 6 December a drinking water main broke beside the Champ de Mars in Paris. Water cut for thousands, a RER C station flooded. One model of both networks sees the second failure coming.
date: 2026-12-18
institution: City water and rail
problem: A water main and the rail station beneath it are run by different operators, so what a break will reach is worked out in the moment
source_url: https://france3-regions.franceinfo.fr/paris-ile-de-france/paris/paris-rupture-d-une-canalisation-d-eau-potable-pres-de-la-tour-eiffel-des-stations-de-metro-fermees-3461750.html
corroboration_url: https://www.lefigaro.fr/conjoncture/paris-les-images-d-importantes-inondations-pres-de-la-tour-eiffel-apres-la-rupture-d-une-canalisation-le-rer-c-perturbe-20261207
architecture_url: https://codeatoms.ai/industrial-data-ontology/
architecture_label: The industrial data ontology design
deploy_url: /deploy/mistral-small-4/
deploy_label: Deploy Mistral Small 4
cover_photo: /assets/blog/paris-water-main-break-france.jpg
cover_alt: Apartment buildings along a stone quay of the Seine in Paris under a grey sky, with a bridge arch at the right
cover_credit: Photo: Adrien Olichon, Paris · Pexels (cropped)
description: A Paris water main broke on 6 December and flooded a RER C station. French sovereign AI joins the water and rail networks in one model an operator holds.
---
## The problem

On Sunday 6 December 2026, at about 11:30, a drinking water main broke under the pavement at the corner of the quai Jacques Chirac and the avenue de Suffren in Paris.
[France 3](https://france3-regions.franceinfo.fr/paris-ile-de-france/paris/paris-rupture-d-une-canalisation-d-eau-potable-pres-de-la-tour-eiffel-des-stations-de-metro-fermees-3461750.html) reported that thousands of users in the 7th and 15th arrondissements lost their tap water.

The water rose to 80 centimetres in the street, then ran down into the Champ de Mars station of the RER C.
[Le Figaro](https://www.lefigaro.fr/conjoncture/paris-les-images-d-importantes-inondations-pres-de-la-tour-eiffel-apres-la-rupture-d-une-canalisation-le-rer-c-perturbe-20261207) reported thousands of cubic metres of water in the station and on the tracks, and the station still closed the next morning.

Water came back to homes at about four in the afternoon.
The crews on the day did what crews do: closed the valves, pumped the station, checked the signals.

## How it runs today

A city's water mains and the rail lines beneath them are mapped by different operators, in different systems.
Each one knows its own assets well.

What neither map holds is the line between them: which main runs over which station, which cable room sits below which valve.
So when a main breaks, what it will reach next is worked out by phone, in the first hour.

## What the AI does

One ontology holds both networks as one model: every main, valve and pressure zone, and every station, cable room and signal box beneath them, joined where they meet.
When pressure drops on one main, agents read the model and draft the list of what lies below it, and the valves that isolate it fastest.

The duty engineer at the water operator approves the valve plan.
The rail operator's duty officer sees the same list at the same minute, and decides on the station.

## How it is deployed

The model runs on Mistral Small 4, an open weight model made in France, on servers the operators hold in France.
The ontology is code in their own repository; the records of both networks never leave their walls.

Each operator keeps its own data and its own decisions.
What they share is the map of where their assets meet, and a record of every action taken on it.

## Why the operator owns it

A city learns from every break.
When the judgment of each one stays with the operators, the next break is met with what the last one taught.

That is French sovereign AI in practice: models from France, on hardware held in France, and the learning kept by the people who run the city.

We are building French Stack to help French Sovereign AI win, in France and across Europe.
