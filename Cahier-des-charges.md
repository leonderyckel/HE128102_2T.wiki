# Cahier des charges


### Présentation du client

La cliente, Géraldine Durant fait du développement web ainsi que de la mise en production et gère la maintenance de ces sites pour ses clients. Elle travaille notamment avec différent Framework que ce soit en Javascript ou en python pour réaliser les front-end et les back-end. Avec plus de dix années d'expérience dans le domaine, sa maîtrise du jargon technique et sa capacité à communiquer indiquent clairement qu'elle possède une compréhension solide des besoins de son projet.



### Présentation du projet

Étant donné que chacun des sites de la cliente se trouvent sur des hébergeurs différents, la maintenance de ceux-ci lui prend beaucoup de temps car elle doit aller sur chaque hébergeur pour vérifier le bon fonctionnement de chaque site cela limite donc le développement qu'elle pourrait faire et sa base de client potentiel.

Il faut donc développer un outil de monitoring afin de centraliser la surveillances des site et de pouvoir suivre le bon fonctionnement (ou non!) des services qu'elle propose à ses clients avec un Dashboard convivial qui afficherait la liste des sites ainsi que leurs état de fonctionnement (délai ,temps de chargement de la page ,etc) avec des indicateurs du type d'erreur en cas de problème. Il faudra aussi une interface en ligne de commande pour pouvoir investiguer sur un site en particulier. L'objectif principal est de fournir une solution de monitoring fiable et conviviale pour regrouper et gérer les  différents services.

Étant donné les compétences de la cliente, seul le développement sera nécessaire. Une fois le produit développé, la cliente pourra le prendre en charge elle-même la maintenance de celui-ci. Néanmoins, l'outil de monitoring devra donc être développé en python car c'est outil de travail principal.

### Cible

l'outil sera seulement utilisé par notre cliente,une personne compétente dans le domaine de l'informatique. 


### Objectifs

L'outil de monitoring devra centraliser la surveillance des sites et remplir les objectifs suivants :
* Surveiller en continu la disponibilité des services en ligne.
* Si il ne fonctionne pas --> indicateurs de performance pour voir les problèmes et d'où ils viennent: code du site, serveur, connectivité ip?
* Fournir une interface utilisateur Web (Dashboard) permettant de visualiser l'état des services en temps réel.
* Offrir une interface en ligne de commande lors d'investigation sur un site en particulier.
* Offrir une surveillances des services et des notifications en cas de défaillances de ceux-ci



### Fonctionnalités requises

-Dashboard sur un écran dédié :
* Affichage en temps réel de l'état de disponibilité des services surveillés.
* Possibilités d'avoir une notifications d'incidents.
* Possibilité de rechercher et trier les services surveillés.

-Interface en ligne de commande (lors de l'investigation sur un site en particulier) :
* Voir les ports ouvert sur le serveur.
* temps de chargement
* Tests personnalisés en fonction de chaque site.
* Gestion des utilisateurs et des autorisations.

-Surveillance des services :
* Notifications en cas de défaillance des services -->pourquoi pas créer une échelle d'importance des notifications pour ne recevoir que les plus critiques lors des week-end ou la nuit
* 	Prise en charge de différents types de services (HTTP, FTP, SMTP, etc.).
* 	Gestion des délais de réponse et des seuils d'alerte.

### Contraintes

* développement en python
* faire un diagnostic fiable et personnalisé en fonctions des différents services
