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

### 5. Activez le vMotion sur le vmKernel ‘Management Network’

<details>
<summary>5.1 Dans les 2VM, allez dans mise en réseau --> NIC VMkernel--> clique droit sur le groupe de port Managment network. Cliquez sur modifier les paramètres et activez le vMotion en cochant la case vMotion dans la section services</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/028e41db-f395-4851-a8c6-5f06760ac6c0)
</details>

### 6. Validez que vous pouvez migrer vos VM d’un hôte à l’autre

# Sources