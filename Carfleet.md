# Introduction
**AMT-Carfleet** est une application de désérialisation de données pour le projet [Carfleet](https://www.carfleet.ch/). Ce travail est réalisé dans le cadre d'un laboratoire du module AMT du Bachelor Informatique est Systèmes de Communication.

Ce document est le manuel technique de l'application. Il explique les différents choix d'implémentations prises au cours du développement.

# Librairies utilisés
Les données fournies par l'API graph ql sont au format JSON et la librairie standard Java ne supporte que la désérialisation d'_ObjectStream_. L'objectif du laboratoire n'étant pas de concevoir un parseur JSON, nous allons utiliser une librairie de sérialisation JSON.

## Comparatif des options
Notre premier critère est la popularité de la librairie, une librairie utilisée est mieux documenté, il est plus facile d'obtenir de l'aide sur des bugs et à moins de chance d'être abandonnée.

Nous avons donc pris en considération que les 4 librairies les plus utilisées:
* org.json
* Gson
* Jackson
* JSON-P/JSON-B

 
