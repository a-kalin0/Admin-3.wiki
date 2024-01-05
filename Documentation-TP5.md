# Contexte du TP5

Date : 26 décembre 2023.
Vous trouverez le contenu du TP5 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).

# Introduction

Dans le cadre de ce laboratoire, vous allez travailler dans vCenter. Il s’agit de l’outil de gestion centralisée de VMware. Celui-ci permet de gérer plusieurs serveurs esx depuis un seul endroit, de gérer leur licences et de piloter des fonctionnalités avancées comme les Distributed switches, DRS, HA, vSAN, vMotion, …

Vous trouverez quelques informations qui pourront vous être utiles dans le cadre de ce laboratoire sur le [lien](https://moodle.ephec.be/course/view.php?id=15554) de l'énoncé.

# Prérequis

Avoir finit tous les labos précédants

# Documentation  

## Configuration du deuxième hôte
Dans Proxmox, vous devriez trouver un deuxième hote esx. Celui-ci aura l’identifiant 4[GG]2 où GG est votre numéro de groupe.

<details>
<summary>Par exemple si vous êtes le groupe 21 votre esx sera l’esx 4212.</summary>
 
![image](https://github.com/a-kalin0/Admin-3/assets/92320485/b3873fc3-456f-463b-a785-4f60e413e6da)
</details>

Configurez cet ESX :

### 1. Au travers de la console proxmox

1.1 Changez l’adresse IP de management conformément au fichier disponible sur Moodle

<details>
<summary>1.1.1 Dans la console de la vm appuyez sur F2 pour accéder aux paramètres de la vm et connectez-vous avec le login "root" et le mot de passe par défaut "Test1234!"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/fe9585bd-03ca-461f-93e4-3f6ef9502d93)

</details>

<details>
<summary>1.1.2 Pour modifier le mot de passe sélectionnez "Configure Passsword" et choissisez un nouveau mot de passe</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/46bc1b5c-ad76-4b1e-b99e-ff74d8a26144)

</details>

<details>
<summary>1.1.3 Pour modifier l'adresse ip sélectionnez "Configure Management Network"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/243c516d-3e42-4b1e-bc9b-901965044a25)

Sélectionnez "IPV4 Configuration"

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/60cf24f8-445a-49cd-b80f-8333c8662def)

Cochez le 3ème choix pour ensuite mettre l'adresse ipv4 en statique

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/f0cc5b2c-9922-4418-98ac-3ae0523dd587)

</details>

<details>
<summary>1.2 Changez le nom d’hôte de votre esx pour lui donner le nom de la VM (esxGG2 où GG est votre numéro de groupe), pour cela allez dans "Configure Management Network" -> "DNS Configuration"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/dcfacedc-d0eb-43d9-ba79-6a1f2dd75973)

Changez le hostname et appuyez sur "Enter"

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/5d3b7899-b6b9-4d90-bd40-08efecb8611c)

Une fois fait on peut voir que les modifications ont bien été sauvegardées.

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/200664aa-b710-4614-957b-74c536a9e39e)

</details>


### 2. Connectez vous sur le GUI de votre ESX et effectuez les configurations suivantes

<details>
<summary>2.1 Connectez-vous sur l'ESXi via votre nouvelle IP que vous avez définie précédemment en meetant le login "root" et le mot de passe que vous avez changé</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/18b22591-5650-4c61-bf77-83ad9ab71464)

Vous arriverez sur la page suivante
![image](https://github.com/a-kalin0/Admin-3/assets/92320485/59f986a5-ab44-4dc4-8350-9a740a7396a0)

</details>

<details>
<summary>2.2 Créez un vSwitch VMs ayant comme uplink vmnic3</summary>
2.2.1 Pour cela, allez dans _Mise en réseau_ --> _commutateur virtuel_ --> _ajouter un commutateur virtuel standard_
2.2.2 Mettez comme nom du switch _VMs_ et choissisez le vmnic3 

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/d91cf54a-dde4-4cfd-bd9e-dcc40923b4bf)

</details>

<details>
<summary>2.3 Créez un vSwitch SAN ayant comme uplink vmnic2</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/50ccc244-d69f-477f-8e8d-e4b0a98a9a19)

</details>

<details>
<summary>2.4 Créez un vSwitch vMotion ayant comme uplink vmnic1</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/b3b35857-3586-4fea-beec-f4d38428c550)

</details>

<details>
<summary>2.5 Supprimez le Port Group VM Network</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/263c018c-9fac-430c-a569-cfceeae277a7)

</details>

<details>
<summary>2.6 Créez un port group VMs sur le vSwitch VMs en lui attribuant le VLAN ID adhoc dans notre cas c'est le 221</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/0d8f4994-e1b8-4ea3-9138-8a3de946fbf7)

</details>

<details>
<summary>2.7 Creéz un port group SAN sur le vSwitch SAN</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/fd586674-2f9b-4621-96cd-089fc5a08378)

</details>

<details>
<summary>2.8 Créez un port group vMotion sur le vSwitch vMotion</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/f454ab38-fe03-4150-a343-ada1ba3f262c)

</details>

<details>
<summary>2.9 Créez un VMKernel dans le port group SAN avec l’IP ad-hoc dans notre cas c'est le 10.0.2.121</summary>
Allez dans _NIC VMkernel_ --> _ajouter un NIC VMkernel_

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/10f70f3b-8b54-4011-86c6-e32d6473c5bf)

</details>

<details>
<summary>2.10 Créez un adaptateur de stockage iSCSI, pour ce faire cliquer sur iSCSI logiciel</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/a957ee43-36a3-422c-ac07-30c302c34e33)

</details>

<details>
<summary>2.10.1 Activez l’authentification CHAP et liez le VMKernel attaché au port group SAN</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/b2ad9f17-9444-40dc-be9e-9b27218777dc)
</details>

<details>
<summary>2.10.2 Introduisez l’IP ad-hoc dan le champ ‘dynamic discovery’</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/4d705d1c-e65f-4d42-8035-3518a937f9c9)
</details>


### 3. Connectez vous sur la console vCenter1 avec vos identifiants labo

<details>
<summary>3.1 Pour vous connectez au vCenter1, déconnectez vous et créez une entrée dans votre host file pour l'URL vcenter.ephec-ti.labo vers 172.31.91.100</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/815ed540-24a3-4049-b094-2da63774e098)
</details>

Au moyen d'un navigateur web rendez-vous sur le [Vcenter](https://vcenter.ephec-ti.labo/) 
<details>
<summary>3.2 ...et connectez vous avec vos identifiant labo (les mêmes que ceux utilisés pour vous connecter au Proxmox)</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/7ec96ac9-41df-44dd-90f1-dfbec0454563)
</details>

### 4. Créez un cluster dans le Datacenter ‘Labo’ et ajoutez-y vos ESX
<details>
<summary> 4.1 Allez le menu "Centres de données" </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/a5049bd9-56d8-4e4b-81b3-c9bac13e3286)

</details>

<details>
<summary>4.2 Clisuez sur le datacenter "Labo"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/7acf617f-7065-4def-ac44-8a188720887b)

</details>

<details>
<summary>4.3 Cliquez sur le bouton "ACTION" --> "Nouveau cluster"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/651cbd0a-fe54-4e6b-a9e7-84314b252178)

</details>

<details>
<summary>4.4 Donnez un nom à votre cluster et activez les options si vous le jugez nécessaires </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/402c6f34-83bd-44d2-a401-2da05e9ca891)

</details>

<details>
<summary>4.5 Valider la configuration du cluster </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/02d09da2-6a03-4ee2-aa97-d590a9c13a24)

</details>

<details>
<summary>4.6 faites un click droit dans le menu de gauche sur votre cluster que vous venez de créer et cliquez sur "ajouter des hotes"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/9fe883ca-539c-40a6-b51c-91f5bc2ddb3c)

</details>

<details>
<summary>4.7 "Cliquez sur "ajouter un hote" </summary>
Indiquez-y l'adresse ip, le nom d'utilisateur et le mot de passe de vos 2VM dans la première fenêtre.

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/750b9158-580c-4987-b093-91c84c008f02)

... et acceptez l'alerte de sécurité et cochez toutes les empreintes : 
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/88b8ceb8-f4a1-49a1-b319-bd6e1a7f575d)

Cliquez sur "suivant" et puis sur "Terminer"
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/d56dbac6-2189-40d6-8329-50ddf41d3a6b)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/5fd73a42-5d94-49f8-862f-d713035b7ff8)

</details>
<details>
<summary>4.8. Dans la première VM (.21), revenez sur vos VM dans l'interface ESXi et allez dans dans "Mise en réseaux"--> "NIC VMkernel" et supprimer le vmk1 "vMotion".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/88295c7e-208d-410d-8398-07a4bb30d239)
 
</details>

<details>
<summary>4.9. Dans la nouvelle VM (.121), toujours dans le menu "Mise en réseau", allez dans "Groupe de ports" et pour tous les groupes de ports sauf poue celui nommé "VMs", modifier l'ID du VLAN pour le mettre à 0. </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/7d005323-c868-442c-93f3-c004e201eb12)

</details>

<details>
<summary> 4.10. Dans la nouvelle VM (.121), toujours dans le menu "Mise en réseau", retournez dans "NIC VMkernel", modifiez l'adresse du VMkernel SAN pour lui attribuer la 10.0.2.21 </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/d14d6c56-7047-4795-af42-bca23ab0030f)

</details>

<details>
<summary> 4.11. Dans la nouvelle VM (.121), toujours dans le menu "Mise en réseau", allez dans "Commutateur Virtuel" et modifiez les paramètres du switch "VM" et déroulez l'onglet "Sécurité" et cochez "Accepter" pour les 3 paramètres.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/6cfd1c1c-ddf6-4fa4-9d96-f7f242107535)

</details>

<details>
<summary>4.12 Attendez quelques minutes et vérifiez bien dans le menu "Stockage" --> "Bande de donnée" que les 2 datastores sont visible ("ISO" et le "datastore1" dans notre cas). </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/2523aa3e-e6ab-4522-968c-468ee4f92dc0)

</details>
 
### 5. Activez le vMotion sur le vmKernel ‘Management Network’

<details>
<summary>5.1 Dans le menu de gauche, allez dans le cluster et cliquez sur une de vos 2 VM --> "Configurer" --> "adaptateur VMkernel"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/3e9d0b7f-08d9-4702-b512-50fd7ec313bd)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/d676a78d-a0b3-4a00-80db-7332f5e6f9ec)

</details>
<details>
<summary>5.2 A coté du VMkernel "Management Network"(vmk0) --> cliquez sur les 3 petits points --> "modifier" </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/7180359f-d06f-40df-99d6-4fbd4776e3ee)

</details>

<details>
<summary>5.3 Cochez le service "vMotion" </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/76675cfe-1c67-44ee-aa6b-886830826fca)

</details>
<details>
<summary>5.4 Faites de même pour la seconde VM </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/370d49fd-0ed6-45cf-84a8-ad1dcc3820e2)

</details>
<details>
<summary>5.5 Retournez sur vos machine virtuelle  dans le menu de gauche et faites un click droit --> "Mode de Maintenance" --> "Quitter le mode maintenance" sinon, vous ne saurez pas migrez vos VM</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/02747097-da99-49e7-a69a-518ebda8da16)

</details>
<details>
<summary>5.6 Vérifiez que le SSH est activé sur les 2 VM dans le Vcenter en faisant un click droit sur une VM dans le menu de gauche--> sous menu "Configurer"--> descendez jusqu'au sous-menu "Système"--> "Services" --> cochez le SSH si nécessaire --> "Démarrer" </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/e781a125-2b8e-4165-b0a5-661ad0fc6498)

</details>
<details>
<summary> 5.7 Si l'affichage du SSH n'est pas correcte (SSH reste décoché, Allez dans l'interface ESXi pour vérifiez que le SSH est activé sur les 2 VM : dans le menu de gauche "Hôte"--> sous menu "Gérer" --> Onglet "Services" --> click droit sur "SSH" --> "Démarrer" </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/860e5f8c-38de-47a1-857d-69ada821a247)

</details>

### 6. Validez que vous pouvez migrer vos VM d’un hôte à l’autre

<details>
<summary> 6.1 Cliquez sur une de vos VM de l'ESXi (le client Windows par exemple) dans le menu de gauche du vCenter --> "Migrer"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/83009a40-d1fd-47d7-95ac-e80110f3c390)

</details>
<details>
<summary> 6.2 Choisiissez la première possibilité comme vous voulez juste migrer vos VM sans migrer le stockage</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/8693783d-6b88-49cc-b368-57d96b62b864)

</details>
<details>
<summary> 6.3 Dans la fenêtre suivantes, choisissez la VM de destination (la .121 dans notre cas) </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/17af0334-663d-46c0-825b-9b9e497fe564)

</details>
<details>
<summary> 6.4 Dans la fenêtre suivantes, choisissez l'adaptateur réseaux qui est lié à la VM que l'on veut migrer (1seul choix possible normalement). </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/5c12318f-0309-47b2-9019-37620068c2c1)

</details>
<details>
<summary> 6.5 Validez la migration dans la dernière fenêtre </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/341366af-eb1a-410f-8934-f26faa476822)

</details>
<details>
<summary> 6.6 Vous pouvez bien voir que la migration a fonctionné dans l'interface ESXi des 2 VM (le Client Windows a bien été transféré de la .21 ou esx211(première image) à la .121 ou esx212(seconde image)) </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/40bc12c9-f2b8-4264-9810-e0b63c73befa)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/77942cee-dfac-420c-a2be-95793e53af68)

</details>
<details>
<summary> 6.7 On peut également le constater dans le vCenter en allant sur notre cluster sur une de nos VM -->"VM". La VM "Client Windows" apparait bien</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/7c7feeb9-7e5b-4e4b-bada-ff2c96bef10e)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/267d6e09-e074-4e0e-a1d6-1b636ff9561f)

</details>

# Sources