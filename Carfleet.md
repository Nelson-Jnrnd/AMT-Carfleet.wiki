Ce document est le manuel technique de l'application. Il explique les différents choix d'implémentations prises au cours du développement.

# Choix d'implémentation
## Structure
Nous avons modélisé la structure des JSON en entier, donnant une classe à chaque objet/tableau. Cela nous permet d'avoir une plus grande flexibilité si la structure des données venais à changer dans le futur.

La classe _Data_ est générique, spécifiant une classe de la hiérarchie _Item_. Elle précise la structure interne des données contenus dans le tableau de _Board_. _UpperItem_ correspond à la structure englobante dans le JSON Driver et _LowerItem_ la structure items et subitems dans le Json Car et Driver respectivement.

## Entity
Les données sérialisées sont stockées dans des classes Driver et Car qui hérite de la même classe Entity pour factoriser les attributs communs _account_id_ et permettre le polymorphisme des les données traitées.

## Factory
Nous utilisons le design pattern Factory pour la création des entités. Le raisonnement est que cela nous permet d'éviter le couplage entre notre structure et la désérialisation en tant que tel. Les tests effectués comme vérifier la structure du JSON ne sont pas contenus dans la hiérarchie.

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
