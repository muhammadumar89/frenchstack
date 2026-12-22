Canonical: https://frenchstack.ai/ia-souveraine/eau/

Eau 

# IA souveraine pour l'eau. 

Écrit pour celles et ceux qui exploitent l'eau potable et l'assainissement en France. Les quatre critères de l'IA souveraine française, appliqués à une usine de traitement et à son réseau, et les modèles Mistral qui conviennent à chaque partie du travail. §01 La situation 

## Un litre sur cinq n'arrive jamais au robinet. 

En 2024, le rendement moyen des réseaux de distribution d'eau potable en France était d'environ 79,2 % : pour cinq litres mis en distribution, un litre revient au milieu naturel sans passer par le consommateur, selon Eaufrance , d'après le rapport national de l'observatoire publié le 25 juin 2026. Le communiqué de l'observatoire du 25 juin 2026 indique 21 % de fuites et 19 % de services sous le seuil fixé par le décret de 2012. §02 Comment 

## Les quatre critères, appliqués à une usine. 

Chaque critère est un fait sur l'exploitant : à qui les poids, à qui le matériel, à qui les données, à qui la décision. 

Critère Dans un service d'eau ou d'assainissement 

Des modèles à poids ouverts qu'il détient, Mistral en tête L'exploitant détient une copie des poids de chaque modèle. Un programme de pompage n'attend jamais un service de modèle extérieur à l'usine. 

Du matériel en France Les poids tournent sur des serveurs de l'usine ou de la salle de l'exploitant en France, isolés d'internet et séparés du réseau de commande des pompes et des vannes. 

Des données sous le droit français et européen Les relevés de compteurs, l'état des pompes, les résultats d'analyse et la trace de chaque action restent dans le périmètre de l'exploitant. 

Une personne nommée décide Les agents préparent l'ordre de recherche de fuites, le programme de pompage et l'ordre de maintenance. Le responsable d'exploitation approuve chacun, et chaque approbation est tracée. 

Les quatre critères sont ceux de la définition de l'IA souveraine française, version 1.0. Ceci est une conception de déploiement, écrite pour un service d'eau en France. §03 Les modèles 

## Quel modèle Mistral pour quelle partie du travail. 

Les faits sur chaque modèle sont sur sa page Déployer, lus sur la fiche du fabricant. 

- 

Mistral AI 

### Timestral 

Prévoit les prochains relevés d'un compteur de secteur ou d'une pompe avec une fourchette : le débit de nuit qui sort de la prévision devient un ordre de recherche de fuite. Assez petit pour tourner près des compteurs. 

- 

Mistral AI 

### Ministral 3 

Tourne à l'usine sur une seule machine : lit le cahier de quart et la fiche d'analyse, prépare la relève, et fonctionne sans connexion vers l'extérieur. 

- 

Mistral AI 

### Mistral Small 4 

Tourne dans la salle de l'exploitant : rédige l'ordre de maintenance et répond aux questions de l'ingénieur sur les données de l'usine. §04 La valeur 

## L'exploitant détient le modèle de son réseau et la décision. 

Des modèles à poids ouverts sur du matériel en France, le réseau écrit comme une ontologie que l'exploitant possède, et un responsable nommé qui approuve chaque action. Demander un déploiement IA souveraine Quel modèle Mistral choisir Timestral 

Commencer ici 

## Apportez une opération et une équipe. 

Commencez par un déploiement guidé sur vos propres données, entre vos propres murs, en France. Demander un déploiement Voir ce que nous déployons
