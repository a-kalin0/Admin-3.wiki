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

<summary>2.2.5 Le chemin \\WIN-P1H6ECOJ2RO\Users\Administrator\Desktop\Admin\Scripts qui est affiché nous montre comment accéder à notre dossier. Notez-le quelque part et une fois fait cliquez sur "Done".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/d68042be-cc45-45de-9f8e-eec43ed2fc60)

</details>

2.3 Placez deux fichiers dans ce dossier : creation.csv et suppression.csv

* Ces fichiers ont déjà été crée normalement lors du labo 3 dans le point [Scripting](https://github.com/a-kalin0/Admin-3/wiki/Documentation-TP3#4-scripting).

2.4 Créez une GPO qui crée automatiquement un disque réseau U: associé à ce dossier partagé, pour tout les utilisateurs du domaine étant membre du groupe ‘HR’.

<details>
<summary>2.4.1 Revenez sur le "Server Manager". Cliquez sur "Tools" --> "Active Directory Users and Computers".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/5f579be7-05e8-4a2f-bef9-4b9918be67c8)

</details>

<details>
<summary>2.4.2 Faites un clique droit sur le nom du domaine, cliquez sur "New"--> "Organizational Unit".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/16fbc85f-c0f4-44d2-a5b3-faa7c2a8e5cd)

</details>

<details>
<summary>2.4.3 Nommez l'OU dans notre cas "OU-HR" puis cliquez sur "OK"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/40d9802a-7572-4e6a-a3b5-0ea9d6cf8641)

</details>

<details>
<summary>2.4.4 Retournez dans l'OU "groupes" et déplacez le groupe "HR" créé précédemment dans la nouvelle OU "OU-HR". Un message s'affiche et cliquez sur "Yes"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/bc5b5a1f-3de2-4166-97e8-fff78478391b)

</details>

<details>
<summary>2.4.5 Ajoutez l'utilisateur dont vous voulez donner l'accès au disque réseau dans notre cas c'est l'utilisateur "Arthur". Répétez l'opération pour tous les utilisateurs à qui vous voulez donner accès à la ressource. Pour ce faire allez dans le dossier "Users" et faites un clique droit sur l'utilisateur en question et cliquez sur "Move ..."</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/348e9f80-e8a9-4562-bcac-bd41988a7ff5)

</details>

<details>
<summary>2.4.6 Sélectionnez l'OU "OU-HR" et cliquez sur "Ok".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/cb07813d-9a88-4bce-910b-be9616a536e5)

</details>

<details>
<summary>2.4.7 Afin de créer la GPO pour créer automatiquement le disque réseau, retournez sur le server manager, cliquez sur "Tools" --> "Group Policy Management"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/a99fa9ef-6bb4-465a-aa86-345d284636f2)

</details>

<details>
<summary>2.4.8 Déroulez le menu "Forest" --> "Domains" --> "3TL2-7V2.lab" (qui est le nom du domaine) et faites un clique droit sur "OU-HR" --> "Create new GPO in this domain, and Link it here ...".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/e534e232-bcbe-4114-8def-aa9e4acb9251)

</details>

<details>
<summary>2.4.9 Nommez votre GPO, dans notre cas "OU-HR-SHARE" et cliquez ensuite sur "OK"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/ad1a5004-f743-4666-909b-f04e6e0150a7)

</details>

<details>
<summary>2.4.10 Votre GPO est maintenant visible dans "OU-HR". Une fois dedans faites un clique droit dessus --> "Edit"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/5aef1a4b-5568-4787-8fed-13985fe6adb8)

</details>

<details>
<summary>2.4.11 Une fois arrivé dans ce menu, déroulez les onglets suivants --> "User configuration" --> "Preferences" --> "Windows Settings" et cliquez sur "Drive Maps".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/8d61c6fb-05e6-4b5a-9bd6-bb455e6a9b9f)

</details>

<details>
<summary>2.4.12 Faites un clique droit, cliquez sur "New" et sur "Mapped Drive".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/1652f3aa-d85b-40e3-b7ec-74ecc8194730)

</details>

<details>
<summary>2.4.13 Dans le champ "location", mettez le lien vers le disque réseau que vous avez obtenu précédemment, dans "Drive Letter", Laissez les cases cochées et choisissez une lettre de votre choix pour le "Use" coché. Cliquez ensuite sur "Apply".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/e5211d30-e37c-4187-8b42-961d9d761940)

</details>

<details>
<summary>2.4.14 Cliquez sur l'onglet "Common" et cochez 
"Run if logged-on user's security context (user policy option)" et "Item-level targetting" afin d'appliquer cette GPO quand l'utilisateur se connecte. Cliquez ensuite sur "Targetting ...".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/942e614d-2cec-4ce5-b02d-a9f7ba6c349d)

</details>

<details>
<summary>2.4.15 Cliquez sur "New Item" --> "Security Group".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/c6c04560-c5e3-4d86-8ae8-bc05d4657cfa)

</details>

<details>
<summary>2.4.16 Ecrivez dans le champ "Group" le nom du groupe des ressources humaines, dans notre cas "HR". Cliquez ensuite sur "OK".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/8abe5589-d3bf-4b8c-9d35-d6dbc1d6789b)

</details>

<details>
<summary>2.4.17 Cliquez sur "Apply" --> "OK".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/355a0da2-e855-4903-9304-8827437cd652)

</details>

### 3. Exécution automatique du script

Maintenant que les membres de l’équipe HR sont capables d’accéder aux fichiers creation.csv et suppression.csv et d’en modifier le contenu, il va être nécessaire d’utiliser ces fichier pour créer/supprimer automatiquement les utilisateurs associés.

3.1 Validez que vos script fonctionnent avec leur fichier csv associés.

<details>
<summary>3.1.1 La création automatique du disque réseau étant finie. Afin de tester cela, connectez-vous à la session de l'utilisateur dont nous avons donné les accès dans notre cas "Arthur" sur l'une de vos machines</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/b873929e-167e-408b-bb22-9319c4d31b0d)

</details>

<details>
<summary>3.1.2 Allez dans l'explorateur de fichier --> "This PC". Le nouveau disque réseau est présent normalement.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/ef1726f1-88f9-49c5-b9a3-82af017513f1)

</details>

<details>
<summary>3.1.3 En y entrant, vous devriez voir les fichiers .csv et vous aurez pourrez les éditer.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/163b73e5-aac6-47e9-b836-a6214f689ac8)# 

</details>

3.2 Paramétrez votre Active Directory pour lancer les script de création et de suppression d’utilisateurs automatiquement toutes les heures sur base du contenu des fichiers présents dans le dossier partagé.

* Cette étape a normalement déjà été faite si vous avez fait le labo 3 dans le point [Automatisation](https://github.com/a-kalin0/Admin-3/wiki/Documentation-TP3#5-automatisation)

### 4. Aller plus loin

4.1  Lorsque vous définissez les droits NTFS sur un dossier ou un fichier, il est possible de donner des accès en lecture seule, en lecture et écriture ainsi qu’un ‘full access’. Quelle est la différence entre ces trois niveaux de privilèges?

* Lecture seule : Permet à l'utilisateur de visualiser les fichiers et dossiers mais pas de les modifier.
* Lecture et écriture : Donne l'autorisation de visualiser et de modifier les fichiers et dossiers.
* Full access : Donne tous les droits, y compris la modification des permissions et la suppression des fichiers.

4.2  Il est possible de paramétrer le partage de fichiers au travers de l’explorateur de fichier Windows ou du gestionnaire de serveur. Quel est la différence entre ces deux méthodes? 

* Via l'explorateur de fichiers Windows : C'est une méthode simple et rapide pour partager des fichiers, adaptée pour les utilisateurs moins expérimentés.
* Via le gestionnaire de serveur : Offre plus d'options et de contrôle, idéal pour des environnements de serveur où une gestion fine des accès et des permissions est nécessaire.

## Sources

* [How to share folders based on Group Permissions - Active Directory (AD) | Windows Server 2022 / 2019](https://www.youtube.com/watch?v=_DwzlJS6XYA&ab_channel=NetITGeeks)

* [How to network Drive mapping automatically create on active directory users in OU method](https://www.youtube.com/watch?v=N0BIqICzUZo&ab_channel=Selvasolutions)
