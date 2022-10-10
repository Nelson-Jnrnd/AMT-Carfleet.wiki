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

En se renseignant sur les features des 4 librairies, nous avons remarqué que Gson et Jackson étaient bien plus complets.

Nous avons également compris que la grande différence entre les 2 librairies étaient leur gestion des annotations. Gson est plus utilisé pour les cas où l'on aurait pas accès au code source pour pouvoir ajouter des annotations. Jackson possède beaucoup plus d'options dans ses annotations, notamment le support d'héritage. Pour ces raisons nous avons décidé d'utiliser Jackson.

* [https://examples.javacodegeeks.com/jackson-vs-gson-a-deep-dive/](https://examples.javacodegeeks.com/jackson-vs-gson-a-deep-dive/)

* [https://www.google.com/url?sa=t&source=web&rct=j&url=https://stackoverflow.com/questions/2378402/jackson-vs-gson&ved=2ahUKEwim85--1c36AhXzh_0HHQtbCt8QFnoECA0QAQ&usg=AOvVaw2eBGny26mrDakhQeH2IaH1](https://www.google.com/url?sa=t&source=web&rct=j&url=https://stackoverflow.com/questions/2378402/jackson-vs-gson&ved=2ahUKEwim85--1c36AhXzh_0HHQtbCt8QFnoECA0QAQ&usg=AOvVaw2eBGny26mrDakhQeH2IaH1)

* [https://javarevisited.blogspot.com/2016/09/top-5-json-library-in-java-JEE.html?m=1](https://javarevisited.blogspot.com/2016/09/top-5-json-library-in-java-JEE.html?m=1)

* [https://www.innoq.com/en/articles/2022/02/java-json/](https://www.innoq.com/en/articles/2022/02/java-json/)
