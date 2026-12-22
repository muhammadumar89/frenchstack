Canonical: https://frenchstack.ai/french-sovereign-ai/water/

Water 

# French sovereign AI for water. 

Written for the people who run drinking water and wastewater services in France. The four tests of French sovereign AI, applied to a treatment plant and its network, and the Mistral models that fit each part of the work. §01 The current state 

## One litre in five never reaches a tap. 

In 2024 the average yield of drinking water networks in France was about 79.2 percent: of five litres put into distribution, one returns to the natural environment without reaching a consumer, Eaufrance reported , from the national observatory report published on 25 June 2026. The observatory's own release of 25 June 2026 gives 21 percent lost to leaks and finds 19 percent of services below the leak threshold set by decree in 2012. §02 How 

## The four tests, applied to a treatment plant. 

Each test is a fact about the operator: whose weights, whose hardware, whose records, whose decision. 

Test At a water or wastewater operation 

Open weight models it holds, led by Mistral's The operator holds a copy of the weights of every model it runs. A pump schedule never waits on a model service outside the plant. 

Hardware in France The weights run on servers in the plant or the operator's own hall in France, air gapped from the internet and apart from the control network of pumps and valves. 

Records under French and European law Meter readings, pump states, sampling results and the record of every action stay inside the operator's perimeter. 

A named person decides Agents draft the leak search order, the pump schedule and the maintenance order. The operations manager approves each one, and every approval is on the record. 

The four tests are those of the definition of French sovereign AI, version 1.0. This is a deployment design, written for a water operation in France. §03 The models 

## Which Mistral model does which part of the work. 

Facts for each model are on its Deploy page, read on the maker's own card. 

- 

Mistral AI 

### Timestral 

Forecasts the next readings of a district meter or a pump with a range, so the night flow that does not fit the forecast becomes a leak search order. Small enough to run beside the meters. 

- 

Mistral AI 

### Ministral 3 

Runs at the plant on one machine: reads the shift log and the sampling sheet, drafts the handover, and works with no connection out. 

- 

Mistral AI 

### Mistral Small 4 

Runs in the operator's hall: writes the maintenance order and answers the engineer's questions over the plant's own records. §04 The value 

## The operator holds the model of its network and the decision. 

Open weight models on hardware in France, the network written down as an ontology the operator owns, and a named manager approving every action. Request a deployment French sovereign AI Which Mistral model fits Timestral 

Start here 

## Bring one operation and one team. 

Start with a guided deployment on your own data, inside your own walls, in France. Request a deployment See what we deploy
