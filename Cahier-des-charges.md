# Cahier des charges


### Présentation du client

La cliente, Géraldine Durant fait du développement web ainsi que de la mise en production et gère la maintenance de ces sites pour ses clients. Elle travaille notamment avec différent Framework que ce soit en Javascript ou en python pour réaliser les front-end et les back-end. Avec plus de dix années d'expérience dans le domaine, sa maîtrise du jargon technique et sa capacité à communiquer indiquent clairement qu'elle possède une compréhension solide des besoins de son projet.



### Présentation du projet

Étant donné que chacun des sites de la cliente se trouvent sur des hébergeurs différents, la maintenance de ceux-ci lui prend beaucoup de temps car elle doit aller sur chaque hébergeur pour vérifier le bon fonctionnement de chaque site.

Il faut donc développer un outil de monitoring afin de centraliser la surveillances des site et de pouvoir suivre le bon fonctionnement (ou non!) des services qu'elle propose à ses clients avec un Dashboard convivial qui afficherait la liste des sites ainsi que leurs état de fonctionnement (délai ,temps de chargement de la page ,etc) avec des indicateurs du type d'erreur en cas de problème. Il faudra aussi une interface en ligne de commande pour pouvoir investiguer sur un site en particulier. L'objectif principal est de fournir une solution de monitoring fiable et conviviale pour regrouper et gérer les  différents services.

Étant donné les compétences de la cliente, seul le développement sera nécessaire. Une fois le produit développé, la cliente pourra le prendre en charge elle-même la maintenance de celui-ci. Néanmoins, l'outil de monitoring devra donc être développé en python car c'est outil de travail principal.

### Cible

l'outil sera seulement utilisé par notre cliente,une personne compétente dans le domaine de l'informatique. 


### Objectifs

Notre cliente veut rendre plus facile le suivi et le monitoring des différents sites en centralisant ceux-ci à un seul endroit pour économiser du temps. De cette façon, elle peut se concentrer uniquement sur la création de sites web et augmenter sa base de clients potentiel.


### Fonctionnalités requises

-Dashboard sur un écran dédié :
* Affichage en temps réel de l'état de disponibilité des services surveillés.
* Notifications en cas de défaillance des services -->pourquoi pas créer une échelle d'importance des notifications pour ne recevoir que les plus critiques lors des week-end ou la nuit
* Possibilité de rechercher et trier l'affichage des services surveillés.
* Indicateurs de performances globales des sites.

-Interface en ligne de commande :
* Pour l'investigation sur un site en particulier
* Voir les ports ouvert sur le serveur.
* temps de chargement

-Surveillance et tests :
* Vérification de la disponibilité ip avec des tests de connectivités
* Tests de connexion TCP (serveur)
* Prise en charge de différents types de services (HTTP, FTP, SMTP, etc.).
* Obtention de l'adresse IP du site via le DNS Web
* Confirmation que le site répond en HTTP par une page HTML
* Validation de la stabilité des performances du site dans le temps.
* Indicateurs des délais de réponse et de performance.
* Accès à un historique détaillé des tests effectués sur chaque site, y compris les résultats des tests précédents, les données de performance, les notifications générées, etc

Les sites peuvent être évalués soit manuellement soit automatiquement, il doit être possible de définir la fréquence pour chaque test ainsi qu'investiguer sur un site en particulier.

### Contraintes

* développement en python
* faire un diagnostic fiable et personnalisé en fonctions des différents services

### Planification/Gestion du projet

Etant donné les compétences dans notre cliente dans le domaine nous pourrions prévoir des réunions assez fréquentes toutes les x semaines afin d'avoir son avis et travailler selon la méthode en spirale jusqu'à ce que le logiciel atteigne un état final qui répond aux besoins de notre utilisatrice et aux objectifs du projet.


### Mvp

Nous pourrions créer comme premier prototype une interface qui centralise tous les sites et vérifie simplement si ceux-ci sont joignable mais sans donner d'indicateurs précis ou de tests plus approfondis. 
