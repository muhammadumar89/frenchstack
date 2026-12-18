Canonical: https://frenchstack.ai/blog/paris-water-main-break-france/

Blog · City water and rail 

# One main breaks, two networks stop: French sovereign AI for a city's water and rail 

On 6 December a drinking water main broke beside the Champ de Mars in Paris. Water cut for thousands, a RER C station flooded. One model of both networks sees the second failure coming. Photo: Adrien Olichon, Paris · Pexels (cropped) 

18 December 2026 · Muhammad Umar · Cofounder, French Stack 

## The problem 

On Sunday 6 December 2026, at about 11:30, a drinking water main broke under the pavement at the corner of the quai Jacques Chirac and the avenue de Suffren in Paris. France 3 reported that thousands of users in the 7th and 15th arrondissements lost their tap water. 

The water rose to 80 centimetres in the street, then ran down into the Champ de Mars station of the RER C. Le Figaro reported thousands of cubic metres of water in the station and on the tracks, and the station still closed the next morning. 

Water came back to homes at about four in the afternoon. The crews on the day did what crews do: closed the valves, pumped the station, checked the signals. 

## How it runs today 

A city's water mains and the rail lines beneath them are mapped by different operators, in different systems. Each one knows its own assets well. 

What neither map holds is the line between them: which main runs over which station, which cable room sits below which valve. So when a main breaks, what it will reach next is worked out by phone, in the first hour. 

## What the AI does 

One ontology holds both networks as one model: every main, valve and pressure zone, and every station, cable room and signal box beneath them, joined where they meet. When pressure drops on one main, agents read the model and draft the list of what lies below it, and the valves that isolate it fastest. 

The duty engineer at the water operator approves the valve plan. The rail operator's duty officer sees the same list at the same minute, and decides on the station. 

## How it is deployed 

The model runs on Mistral Small 4, an open weight model made in France, on servers the operators hold in France. The ontology is code in their own repository; the records of both networks never leave their walls. 

Each operator keeps its own data and its own decisions. What they share is the map of where their assets meet, and a record of every action taken on it. 

## Why the operator owns it 

A city learns from every break. When the judgment of each one stays with the operators, the next break is met with what the last one taught. 

That is French sovereign AI in practice: models from France, on hardware held in France, and the learning kept by the people who run the city. 

We are building French Stack to help French Sovereign AI win, in France and across Europe. The industrial data ontology design French Sovereign AI Deploy Mistral Small 4 

Start here 

## Bring one operation and one team. 

Start with a guided deployment on your own data, inside your own walls, in France. Request a deployment See what we deploy
