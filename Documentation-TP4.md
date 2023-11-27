# Contexte du TP4

Date : 27 Novembre 2023.

Vous trouverez le contenu du TP4 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).

# Introduction

Ce quatrième laboratoire va vous mener dans le domaine de l’automatisation.
Afin de faciliter les opérations de gestion des utilisateurs liées à l’Active Directory, vous allez
utiliser votre script pour permettre à un utilisateur (typiquement, les ressources humaines,
appelées souvent RH) de créer et supprimer des utilisateurs automatiquement.
L’objectif est de permettre à un utilisateur n’ayant pas accès à l’Active Directory de gérer les
utilisateurs sans avoir besoin de vous solliciter.
Laboratoire

# Documentation  

### Prérequis

Pour ce laboratoire, assurez-vous d’avoir un serveur Windows configuré comme indiqué
dans le labo 2, ainsi qu’un poste Windows fonctionnel sur le même subnet.
Il vous sera également nécéssaire d’avoir développé les scripts d’automatisation demandéA
dans le labo 3

### 1. File sharing

Dans un premier temps, vous aurez besoin de permettre à un utilisateur n’ayant pas accès à
votre Active Directory de transmettre des informations à celui-ci. A cet effet.
• Créez un groupe de sécurité nommé ‘HR’ et mettez y au moins un utilisateur.
• Configurez votre Active Directory pour avoir un dossier partagé dont tout utilisateur
du groupe HR peut modifier le contenu.
• Placez deux fichiers dans ce dossier : creation.csv et suppression.csv
• Créez une GPO qui crée automatiquement un disque réseau U: associé à ce dossier
partagé, pour tout les utilisateurs du domaine étant membre du groupe ‘HR’.

### 2. Exécution automatique du script

Maintenant que les membres de l’équipe HR sont capables d’accèder aux fichiers
creation.csv et suppression.csv et d’en modifier le contenu, il va être nécessaire d’utiliser
ces fichier pour créer/supprimer automatiquement les utilisateurs associés.
• Validez que vos script fonctionnent avec leur fichier csv associés.
• Paramètrez votre Active Directory pour lancer les script de création et de
suppression d’utilisateurs automatiquement toutes les heures sur base du contenu
des fichiers présents dans le dossier partagé.

### 3. Aller plus loin

- Lorsque vous définissez les droits NTFS sur un dossier ou un fichier, il est possible
de donner des accès en lecture seule, en lecture et écriture ainsi qu’un ‘full access’.
Quelle est la différence entre ces trois niveaux de privilèges?
- Il est possible de paramètrer le partage de fichiers au travers de l’explorateur de
fichier Windows ou du gestionnaire de serveur. Quel est la différence entre ces deux
méthodes? 

## Sources