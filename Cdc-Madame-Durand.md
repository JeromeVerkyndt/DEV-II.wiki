# Cahier des charges "Moniteur de sites web"
## Présentation du projet:
### Client:
Géraldine Durand développeur web full stack en freelance.
### Contexte:
Géraldine Durand gérer la maintenance des sites web de ses clients ce qui lui prend beaucoup de temps. Madame Durand voudrait un outil qui lui simplifierait cette tâche. Elle voudrait un outil qui l’aiderait à la surveillance de ses sites web avec un dashboard qui contient la liste de tous ses sites et qui afficherait l’état des ces sites (le site est opérationnel ou le site a un problème).
### La Cible:
La cible est bien évidemment Géraldine Durand pour la maintenance des sites web de ses clients, mais cet outil aurait aussi un impact sur ses clients, car les problèmes de leurs sites seraient détectés et résolus plus rapidement
## Les Objectifs:
Cet outil va apporter à Madame Durand une grande aide pour la maintenance des sites web. Il va faciliter pour la visualisation et la gestion de l’état de tous les sites web. L’objectif est de faire gagner du temps à Madame Durant pour la gestion de ces sites web.
## Les besoins fonctionnels de l'utilisateur:
* Un dashboarde avec la liste des tous les sites à surveiller avec leur état de fonctionnement (si ils vont bien ou si il y a un problème)
* On pourrait avoir des indices sur l’origine du problème quand il y en a un. Par exemple si le problème vient du code, du serveur, de la connectivité et, etc.
* Un autre espace avec une interface en ligne de commande pour pouvoir investiguer sur un site en particulier et voir son état en profondeur grâce aux commandes.
* Comme les sites sont différents et ne fonctionnent pas de la même manière, il faudrait aussi pouvoir configurer les tests à effectuer sur chaque site
* Un système de notification pour avertir avec en cas de problème sur un site. Mais aussi il faudrait pouvoir gérer ses notifications avec le niveau d’urgence pour les weekends et la nuit pour qu'elle ne soit pas trop encombrante.
## Contraintes techniques:
L’application devra être codée en python pour que la cliente puisse la déboguer elle-même en cas de problème et gérer aussi sa maintenance, son évolution, etc.
## Planning:
Une version utilisable en ligne de commande sera disponible pour début novembre. Cette version servira de test pour Madame Durand pour qu’elle puisse tester et donner son feedback et voir s'il y a des fonctions à améliorer ou à ajouter dans les fonctionnalités de base. Pour mis décembre l’application doit être totalement terminer avec sa version graphique pour que madame Durand puise la deployer dans son activité.
## MVP:
Pour le MVP, l’objectif est d’avoir une application en ligne de commande avec les fonctionnalités principale. On pourrait via des commandes voir la liste des sites, leur état ainsi que le détail des problèmes et dans cette même espace en ligne de commande on pourrait inspecter certains sites plus en profondeur via des commandes.
## Cadre budgétaire:
Le budget du projet s’élève à 4000€ hors TVA ce qui équivaut 80€ de l’heure HTVA pour un travail de 50 heures au total. La première échéance budgétaire correspond à la moitié du prix total soit 2000€, lors de la présentation du MVP et le reste à la réception de l’application fini. 