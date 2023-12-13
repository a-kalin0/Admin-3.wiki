# Contexte du TP4

Date : 27 Novembre 2023.

Vous trouverez le contenu du TP4 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).

# Introduction

Ce quatrième laboratoire va vous mener dans le domaine de l’automatisation.
Afin de faciliter les opérations de gestion des utilisateurs liées à l’Active Directory, vous allez utiliser votre script pour permettre à un utilisateur (typiquement, les ressources humaines, appelées souvent RH) de créer et supprimer des utilisateurs automatiquement.
L’objectif est de permettre à un utilisateur n’ayant pas accès à l’Active Directory de gérer les utilisateurs sans avoir besoin de vous solliciter.

# Documentation  

### 1. Prérequis

Pour ce laboratoire, assurez-vous d’avoir un serveur Windows configuré comme indiqué dans le labo 2, ainsi qu’un poste Windows fonctionnel sur le même subnet. Il vous sera également nécessaire d’avoir développé les scripts d’automatisation demandé au labo 3.

### 2. File sharing

Dans un premier temps, vous aurez besoin de permettre à un utilisateur n’ayant pas accès à votre Active Directory de transmettre des informations à celui-ci. A cet effet.

2.1 Créez un groupe de sécurité nommé ‘HR’ et mettez y au moins un utilisateur.

<details>
<summary>2.1.1 Allez dans "Server Manager" --> Tools --> Active Directory Users and Computers </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/71c4575f-5a52-47b2-8a50-302e6e3250d5)

</details>

<details>
<summary>2.1.2 Allez dans l'OU groupe--> New --> Group</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/aae65701-744a-48a5-bff1-131e1dd56ea2)

</details>

<details>
<summary>2.1.3 Nommez le groupe "HR" et laissez les paramètres par défaut comme on nous demande de créer un groupe de sécurité et que cette option est déjà cochée.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/c93c2d48-ea6b-49a9-926e-29adf13e59f2)

</details>

<details>
<summary>2.1.4 Dans l'OU utilisateurs sélectionnez l'utilisateur déjà créé auparavant puis faites un clique droit dessus --> Add to a group</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/40b88317-7bbe-47f9-a4c9-00392cd5c9ba)

</details>

<details>
<summary>2.1.5 Entrez le nom du groupe "HR" puis cliquez sur "Check Names" une fois souligné il sera reconnu puis cliquez sur "OK"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/02c148d2-d59d-4d4a-b4ac-a3dae5db49ad)

Le message suivant s'affichera si tout s'est bien déroulé

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/0e03a00b-31c6-4e0f-a94f-d7a2af9ce47f)

</details>

2.2 Configurez votre Active Directory pour avoir un dossier partagé dont tout utilisateur du groupe HR peut modifier le contenu.

<details>
<summary>2.2.1 Allez dans le dossier où vous avez créez les scripts d'automatisation lors du labo 3 puis faites un clique droit dessus --> Properties</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/c00217b3-caca-42f9-b8c8-caf0e6c7dd45)

</details>

<details>
<summary>2.2.2 Dans le pop-up cliquez sur l'onglet "Sharing" puis sur "Share"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/365f1966-a6e9-42f1-9c72-eb098261a6b3)

</details>

<details>
<summary>2.2.3 Ensuite tapez le nom du groupe voulu dans ce cas-ci "HR" puis cliquez sur "Add"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/e2e3bd19-b6cc-46c0-9e71-506c4837dc49)

</details>

<details>
<summary>2.2.4 Le groupe "HR" étant ajouté, cliquez sur "Read" pour éditer ses permissions sur le dossier. Sélectionnez "Read/write" afin les HR puissent modifier les fichiers .csv qui sont utilisés pour les scripts d'ajout/suppression d'utilisateur. Cliquez ensuite sur "Share".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/f6e102bc-2988-41f8-821a-5b7bb0d10274)

</details>

<details>

<summary>2.2.5 Le chemin //WIN-P1H6ECOJ2RO/Users/Administrator/Desktop/Admin/Scripts qui est affiché nous montre comment accéder à notre dossier. Notez-le quelque part et une fois fait cliquez sur "Done".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/d68042be-cc45-45de-9f8e-eec43ed2fc60)

</details>

2.3 Placez deux fichiers dans ce dossier : creation.csv et suppression.csv

<details>
<summary>2.3.1 Blabla</summary>

</details>

2.4 Créez une GPO qui crée automatiquement un disque réseau U: associé à ce dossier partagé, pour tout les utilisateurs du domaine étant membre du groupe ‘HR’.

<details>
<summary>2.4.1 Revenez sur le "Server Manager". Cliquez sur "Tools" --> "Active Directory Users and Computers".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/5f579be7-05e8-4a2f-bef9-4b9918be67c8)

</details>

<details>
<summary>2.4.2 Faites un clique droit sur le nom du domaine, cliquez sur "New"--> "Organizational Unit".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/16fbc85f-c0f4-44d2-a5b3-faa7c2a8e5cd)

</details>

### 3. Exécution automatique du script

Maintenant que les membres de l’équipe HR sont capables d’accéder aux fichiers creation.csv et suppression.csv et d’en modifier le contenu, il va être nécessaire d’utiliser ces fichier pour créer/supprimer automatiquement les utilisateurs associés.

3.1 Validez que vos script fonctionnent avec leur fichier csv associés.

<details>
<summary>3.1.1 Blabla</summary>

</details>

3.2 Paramétrez votre Active Directory pour lancer les script de création et de suppression d’utilisateurs automatiquement toutes les heures sur base du contenu des fichiers présents dans le dossier partagé.

<details>
<summary>3.2.1 Blabla</summary>

</details>

### 4. Aller plus loin

4.1  Lorsque vous définissez les droits NTFS sur un dossier ou un fichier, il est possible de donner des accès en lecture seule, en lecture et écriture ainsi qu’un ‘full access’. Quelle est la différence entre ces trois niveaux de privilèges?

* Lecture seule : Permet à l'utilisateur de visualiser les fichiers et dossiers mais pas de les modifier.
* Lecture et écriture : Donne l'autorisation de visualiser et de modifier les fichiers et dossiers.
* Full access : Donne tous les droits, y compris la modification des permissions et la suppression des fichiers.

4.2  Il est possible de paramétrer le partage de fichiers au travers de l’explorateur de fichier Windows ou du gestionnaire de serveur. Quel est la différence entre ces deux méthodes? 

* Via l'explorateur de fichiers Windows : C'est une méthode simple et rapide pour partager des fichiers, adaptée pour les utilisateurs moins expérimentés.
* Via le gestionnaire de serveur : Offre plus d'options et de contrôle, idéal pour des environnements de serveur où une gestion fine des accès et des permissions est nécessaire.

## Sources