# Contexte du TP2

Date : 9 Octobre 2023.

Vous trouverez le contenu du TP2 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).

Dans ce second laboratoire, nous allons exploiter notre hyperviseur ESXi pour y installer un Windows Server et y configurer plusieurs services. 

# Documentation de l'infrastructure

## 1. Prise en main de l'ESXi1 du groupe

### 1.1 Accès à l’ESXi :

<details>
<summary>
1.1.1 Pour commencer ce TP, on va installer un VPN (OpenVPN). Cela nous permettra de nous connecter au Firewault de l'infrastructure en ayant une adresse IP accepté par le pare-feu.
vous pouvez installer le VPN en cliquant sur un des liens en fonction de votre OS.

- Pour Windows : https://openvpn.net/community-downloads/
- Pour Mac : https://openvpn.net/client-connect-vpn-for-mac-os/
- Pour Linux : https://openvpn.net/vpn-server-resources/connecting-to-access-server-with-linux/
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/9a9b36f7-f769-4b5c-8cea-76b48d1cc7e1)
</details>

<details>
<summary>
1.1.2 Pour configurer maintenant le VPN, aller chercher l'icône du VPN (en bas à droite sur Windows) faites un clique droit et cliquer sur "configuration"
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/f62704e6-5181-4c1a-a6ca-e93a44d28f49)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/0e0ce535-39db-448f-903b-15edbb087418)
</details>

<details>
<summary>
1.1.3 Aller dans l’onglet "Avancé" et modifier la destination des fichiers de configurations et des Fichiers log
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/31914fe5-ad05-42f9-9a61-5f353ccf7d4f)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/d9f6bf04-87ee-4a38-b1c0-df460c4a3c07)
</details>

<details>
<summary>
1.1.4 Vous pouvez à présent vous connectez au VPN
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/1a09e63a-c15f-46e4-8129-4f9ab8ab7517)
</details>

<details>
<summary>
1.1.5 Entrer votre Utilisateur et votre mot de passe (le mot de passe se trouve dans le fichier Excel. Attention le fichier ne se trouve pas sur Moodle, pour l'avoir demander à un des professeurs)
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/02be846f-234a-4917-a9ce-0f276b5d103b)
</details>

<details>
<summary>
1.1.6 On va maintenant vérifier si le VPN fonctionne, si le VPN fonctionne correctement vous devriez arriver sur cette page.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/a5624ed0-5f6c-4581-b0d2-984d079db2b5)
</details>

<details>
<summary>
1.1.7 Aller sur ce lien : https://hyp-01.lssystem.be/ et entrer votre Nom d’utilisateur et votre mot de passe (le même que celui pour vous connecter au VPN)
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/807aa8cd-4e70-4122-bc60-dae191222a5c)
</details>

<details>
<summary>
1.1.8 Lancer votre machine virtuelle, veillez bien à choisir la machine virtuelle de votre groupe. Pour voir toutes les machines virtuelles, mettez vous en “Vue dossier”.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/45efac1a-bafa-4216-8a9c-696f13ffa45f)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/6e96cf86-673b-4c59-b58f-abda486ab40f)
</details>

<details>
<summary>
1.1.9 Vous pouvez lancer la machine virtuelle et une fois arrivez sur cette page, entrer votre mot de passe pour vous connecter et laissez "root" pour le login name
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/9d85c688-6ed1-419b-a32b-f284f687fcef)
</details>

<details>
<summary>
1.1.10 Vous devez ensuite modifier l’adresse IP dans votre machine virtuelle par l’adresse IP de votre groupe qui se trouve dans le fichier "infos-adressage-groupes" (le fichier se trouve sur Moodle) et la gateway qui se termine par .254
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/3f2324ea-edb2-4880-b598-739634747d4f)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/2e6f9ef7-702f-4c19-a294-15bd0ccfa6f4)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/472c49dc-a4a2-4452-8086-79497a04179c)
</details>

<details>
<summary>
1.1.11 Une fois les modifications faites, redémarrer la machine virtuelle
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/4b468e31-94ea-4c07-b8df-a536a9ba8abb)
</details>

<details>
<summary>
1.1.12 On peut maintenant accéder à l’interface de gestion de l’ESXi depuis un navigateur à l'adresse suivante "172.31.202.21" (pour notre groupe) en se connectant avec le mot de passe par défaut.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/7704eccb-8a6e-44c0-9215-f6dc92f22d03)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/572aad74-8e7c-46fb-abc3-e33afbaedba6)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/20322b45-f9de-468b-94c0-95a5b8472f83)
</details>

<details>
<summary>
1.1.13 Il est conseillé de changer le mot de passe. Pour ce faire, allez dans les paramètre de la machine virtuelle en appuyant sur “F2” et ensuite dans “Configure Password”
Entrer votre nouveau mot de passe.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/d300df48-444c-4182-8bcc-24a102575682)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/151ef8b9-0d4d-4639-a66b-adb8e70c58c6)
</details>

### 1.2 Modifier hostname et iqn:
Afin d'améliorer la stabilité de l'infrastructure réseau, il nous a été demandé de modifier hostname et iqn. 
<details>
<summary>
1.2.1 Pour modifier le hostname et iqn. Nous allons d'abord aller dans le GUI de notreESX puis allez dans Manage -> Service et démarrez le service TSM-SSH.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/8c169569-a1f2-4f76-9669-1b1cf2f6ac4c)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/79b2a512-7819-4e8f-a028-d80442b80b5e)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/b9351063-2d12-4de5-91ed-83e150854430)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/f6b431bc-9f93-4aa1-92b5-9716329020a8)
</details>

<details>
<summary>
1.2.2 Connectez vous en ssh à votre hote ESX.

```
ssh 172.31.202.21
```
Attention : l'adresse IP ne sera pas la même que la notre dans votre cas
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/9a2f422f-e345-4e73-9e83-11db9ca8fccf)
</details>

<details>
<summary>
1.2.3 Changer le nom d’hote avec la commande suivante :  

```
esxcli system hostname set --host=[hostname]
```

Changer également le nom iqn de votre esx avec la commande suivante : 

```
esxcli iscsi adapter set -A vmhba64 -n iqn.1998-01.com.vmware: [hostname]:1013172761:64
```
Une fois fait, vous pouvez stopper le service TSH SSH
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/b491afea-f0a5-4095-a817-27cbcc531c4e)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/2f9522ec-77fe-4035-9e05-c574059f1a9e)
</details>

### 1.3 Configuration réseau de l’ESXi : 

Pour que nos VMs possèdent les bons VLANs IDs, on va configurer le Port Group correspondant dans notre ESXi.

<details>
<summary>
1.3.1 Pour ce faire on va aller dans “Mise en réseau” -> choisissez VMs et aller dans “Modifier les paramètres”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/ade869ad-8baa-4b5b-bf8e-d59e02b52d86)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/085de6f6-ac54-44aa-809e-113fe7e8f548)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/6e1f76c8-b4c3-4d35-805c-6aa603ecc964)
</details>

<details>
<summary>
1.3.2 Vous verrez que son ID est par défaut 250. Remplacez donc cet ID par l’ID de VLAN qui vous a été attribué
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/24332ca8-c0ce-4a55-915b-0c5075ff0403)
</details>

<details>
<summary>
1.3.3 Ensuite, allez dans l’onglet “VMkernel NICs” et configurez le VMKernel attaché au Groupe de ports SAN avec l’adresse IP de la colonne “ESX1 SAN IP” (du fichier infos-adressage-groupes)
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/bf69e1f6-3abc-4a43-893c-6bd6423f0cc8)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/6013718a-1f61-486c-80fd-fdef50f2140e)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/9729fe49-79f2-414b-b988-dd2f38b03b06)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/be9b47a1-fc32-4d7a-9e59-7f6e493d3587)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/ce438249-07a7-4d1e-9bc7-dff37d130741)
</details>

### 1.4 Configuration du stockage distant : 
On va maintenant rajuter un datastore qui contiendra nos 3 VM que nous crééront au point 2 et 3.
<details>
<summary>
1.4.1 Allez dans le menu "Stockage" de votre ESXi, et ensuite dans l’onglet "adaptateurs". Vous y trouverez un adaptateur iSCSI.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/a14c06e6-78c5-49d9-be89-0bbcb1ba747e)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/dcf0d150-b2dc-4656-b92e-272faec93682)
</details>

<details>
<summary>
1.4.2 Changer “Authentification CHAP” pour utiliser CHAP. Votre login est l’ID de votre groupe (regardez dans l'adressage pour savoir votre groupe ID)
et entrez le mot de passe correspondant
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/f0618956-fc77-4d90-855b-eb08f6f8c3ae)
</details>

<details>
<summary>
1.4.3 Il faut changer également le "Cibles dynmiques" de l’adaptateur pour qu’il pointe sur l’adresse IP correspondant au TrueNAS. Elle se termine par le .1 (donc 10.0.2.1) du subnet de votre ESXi SAN IP.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/2d905c34-0fc8-4fdd-83cd-0ab7965ce2f3)
</details>

<details>
<summary>
1.4.4 Créez ensuite un nouveau datastore sur l’espace de stockage du TrueNas en cliquant sur “Nouvelle banque de données”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/a093cffa-ce6c-44c8-8cfe-e38926b457e5)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/b7bf35c5-a22c-4a61-b726-b28145adf496)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/e1e2fe6e-6917-4f25-bc0f-da8bc513124c)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/086487bd-2d92-4b5a-a85a-821470d351b7)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/68a60452-4479-4854-a3d9-1954b90d7073)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/7b13690c-f4c3-4f27-ab1a-6b7fb776514f)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/5dfec218-c040-4d3f-92f8-331ab99f7ad4)
</details>

## 2. Installation d'un serveur Windows Server

<details>
<summary>
2.1 Pour installer notre serveur Windows sur notre ESXi, on va d’abord créer une machine virtuelle en cliquant sur “Créer/Enregistrer une VM” et on va lui donner : 

- 2 coeurs
- 2Go de RAM
- 50GO de disque dur

et l’ISO disponible dans le datastore ISO (le fichier : SERVER_EVAL_x64FRE_en-us.iso) 

</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/2164638f-97f8-46c5-8a8d-3ec61f2ef518)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/659dfa05-337c-48eb-80ae-655d808e5244)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/9205cef0-d610-45df-aa51-221b5ff2c79e)
</details>

<details>
<summary>
2.2 Veillez a bien choisir le datastore créé précédemment (le _datastore 1_ dans notre cas) pour installer les VM et continuez ensuite l'installation
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/26e3dcf1-2820-46d3-8a1c-7953f9adf06c)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/f4ea08b9-01e4-45bf-9970-0b171d194b37)
</details>

<details>
<summary>
2.3 Pour installer l’ISO sur notre machine virtuelle, aller sur la ligne "Support CD/DVD" et cliquer sur "Parcourir" et choisissez l’ISO "SERVER_EVAL_x64FRE_en-us.iso" 
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/667e21f8-fc94-479e-b8bf-8a7c79a006ee)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/2bb3d144-de56-47b1-b7d7-49e6d68b4eee)
</details>

<details>
<summary>
2.4 Avant de lancer la machine virtuelle, on va installer VMware Tools afin de faciliter l’intégration. 

REMARQUE: il est possible que malgré l'installation des VMware Tools, un message continue à vous indiquer que ceux-ci ne sont pas installés. Si lors du clic droit sur la machine, dans _SE invité_, il vous propose de _démonter les VMware Tools_, c'est que l'installation s'est correctement déroulé malgré le message d'erreur affiché. 
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/ce1b0e03-dd3e-4e47-9b85-5ae90d6dc095)

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/44ebe6fd-d4b8-4975-9ffc-f7855e159b2a)
</details>

<details>
<summary>
2.5 Vous pouvez maintenant démarrer la VM en cliquant sur "Mettre en tension"
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/1aae1e0d-14c7-4100-8f7f-d3ccbcd78dee)
</details>

<details>
<summary>
2.6 En arrivant sur cet écran, Sélectionnez “EFI VMware Virtual SATA CDROM Drive (0.0)” afin de le lancer sur le disque SATA.
Appuyer sur enter et appuyez encore 2X pour que le démarrage sur le disque se fasse.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/1d5fe975-209a-4ba0-8900-f046d12e2e5a)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/08976c98-b331-4dee-89f1-d22a8cb144b5)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/07094559-b910-4fa6-be96-6011ecf1578d)
</details>

<details>
<summary>
2.7 Lors de l’installation, choisissez la version Standard de Windows Server avec l’option “Desktop Experience” pour pouvoir bénéficier d’une interface graphique dans le cadre du labo. Appuyez sur "Next"
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/3c1cdfd5-1b17-497e-ad98-701a0dd957e3)
</details>

<details>
<summary>
2.8 Accepter les conditions d'utilisation et appuyez sur "Next"
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/04adcd54-177c-420e-a985-ac26141e9ed2)
</details>

<details>
<summary>
2.9 choisissez la seconde option afin de pouvoir personnaliser votre installation 
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/08d55f96-7335-424c-8330-7b9df5d732ff)
</details>

<details>
<summary>
2.10 Ensuite, on va installer le système d'exploitation sur le disque 0 de 50 Go qui est le seul disponible et appuyez sur "Next".
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/2986a83f-b307-401e-8503-fcbe56fd2b6a)
</details>

<details>
<summary>
2.11 Créez un mot de passe pour votre session et confirmez le
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/948d4e2d-ecbf-41ef-be37-e5bc094ad2bc)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/c886c3f8-c4c2-4424-b608-a2a8a462653a)
</details>

<details>
<summary>
2.12 Pour que le clic des touches soit pris en compte, cliquez sur action --> console--> lancer la console distante et acceptez d'ouvrir dans VMWare.
La machine s'ouvrira alors dans VMWare.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/de5df861-81ef-43f4-b5d0-1de57302826b)
</details>

<details>
<summary>
2.13 

- Sur Windows, appuyez sur les touches CTRL + ALT + Suppr 
- Sur Mac : appuyez sur Control + option + suppr

REMARQUE: Une fois que vous arrivez sur la page de login, vous pouvez fermer la machine ouverte dans VMWare et revenir dans la VM ouverte dans ESXi sur votre navigateur.
Entrez votre mot de passe créé lors de l'installation du serveur.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/3250d99a-6f80-48ed-9561-db80e36e9bb3)
</details>

<details>
<summary>
2.14 Lancer "Server Manager" et vous pouvez fermer le pop up qui apparaitra 
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/915df429-95a5-42aa-992f-3be37ed4e5a3)
</details>

<details>
<summary>
2.15 Cliquez sur "Configure this local server"
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/8a5952cb-e5b1-4100-8a88-c92551747cfe)
</details>

<details>
<summary>
2.16 Pour mettre une adresse ipv4 statique, cliquez sur ipv4 adressassigned by DHCP, IPV6 enable
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/8a014568-469c-4f92-840a-2990cfbd3cdf)
</details>

<details>
<summary>
2.17 Faites un clic droit sur le sous-menu "ethernet 0" et cliquez sur "properties"
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/7a4bbd89-c745-4d52-8169-72e44206184d)
</details>

<details>
<summary>
2.18 Ensuite, cliquez sur "Internet Protocol Version 4 (TCP/IPV4)" et puis sur "properties"
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/38c4d1ac-46c4-4e66-adfd-ac18a5d5863b)
</details>

<details>
<summary>
2.19 Entrez l'adresse de votre subnet (disponible dans le plan d'adressage posté sur Moodle) dans le champs "IP adress" ainsi que son masque.
Pour le champs Prefered server DNS mettez l'adresse IP de votre gateway et donnez le DNS de Google dans le champs Alternative DNS (8.8.8.8)
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/945584b7-013d-4348-b562-4026889e66e2)
</details>

<details>
<summary>
2.20 Cliquez ensuite sur close pour fermer la fenêtre actuelle
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/4c0e4e36-0663-4f13-bdc7-79c84e47667d)
</details>

<details>
<summary>
2.21 Refermez ensuite la fenêtre Network Connections
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/b131ca5b-268a-48f6-9199-9db455506b3f)
</details>

<details>
<summary>
2.22 Pour changer le fuseau horaire, scroller vers la droite et cliquez sur le texte à coté situé à coté de Time Zone
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/4cfcb2ff-93a0-4041-a0d6-7136cc0630b6)
</details>

<details>
<summary>
2.23 Cliquez sur Change time zone
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/940f0586-5948-473a-af67-81443b7a00f6)
</details>

<details>
<summary>
2.24 Cliquez ensuite sur le fuseau horaire de Bruxelles* (UTC +01:00 Brussels, Coenhague, Madrid, Paris) *
Valider le changement de fuseau horaire en cliquant sur OK
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/382d18c0-24ee-4863-b36d-9d4abd5a82d5)
</details>

<details>
<summary>
2.25 Ensuite, pour continuer la configuration, cliquez sur Dashboard en haut à gauche
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/12c1934e-865c-498c-8d9d-fa05a4b2ad10)
</details>

<details>
<summary>
2.26 Ensuite, cliquez sur le point 2 "Add roles and features"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/f4de0afd-98a8-4225-80ac-e6d6e605a09d)
</details>

<details>
<summary>
2.27 Une fois arrivée sur cette fenêtre, cliquez sur "Next"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/7d3b0432-6d72-4700-bae1-5c83a6a0343e)
</details>

<details>
<summary>
2.28 Cochez la première option afin de configurer les features et cliquez sur "Next" 
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/4963a0eb-72ea-4256-bd63-833c4948d27a)
</details>

<details>
<summary>
2.29 Dans la fenêtre qui s'ouvre, cliquez sur "Next"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/98fa914e-e9a9-4a87-8236-ab46e15ded25)
</details>

<details>
<summary>
2.30 

Configurer (cocher) les rôles que votre serveur va tenir, et les “features” (consoles de gestion)
qui vont avec :
- Active Directory Domain Service
- DNS Server
- DHCP server
- File Sharing
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/2f654490-6106-4861-b29b-75eb39660765)
</details>

<details>
<summary>
2.31 Validez les features déjà cochées
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/c44e25b0-7d22-4e1d-ae02-64e533733bf8)
</details>

<details>
<summary>
2.32 Appuyez de nouveau sur "Next"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/fefe8514-c646-4b44-bd0c-d13ff65d39e7)
</details>

<details>
<summary>
2.32 Faites de même pour le serveur DNS et DHCP
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/3a217ae8-f3e6-4017-b065-64da47b45f86)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/cd39886f-b7f6-4d15-9784-53f3743ba61d)
</details>

<details>
<summary>
2.33 Pour finaliser l'installation, cliquez sur "Install"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/36ed93ac-461f-44d2-89b2-2a9404ed1c28)
</details>

<details>
<summary>
2.34 Une fois l'installation fini. Promouvez votre serveur en tant que Domain Controller, en choisissant un nom de domaine dans le TLD .lab. Vous trouverez des détails sur cette partie dans le document de Mr. Batugowski sur l’Active Directory, disponible sur Moodle.
Pour ce faire, cliquez sur le lien en dessous de active directory "Promote this server to a domain controller"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/10a669c7-5b1e-4ecc-af77-906acab2eb53)
</details>

<details>
<summary>
2.35 Cochez "add a new forest" et spécifiez un nom de domaine valide dans le TLD.lab
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/3a271a59-ea5c-4297-9ad8-4b0fd8e7a43a)
</details>

<details>
<summary>
2.36 Choisissez un mot de passe pour le Directory Services Restore Mode et cliquez sur "Next"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/c3f34446-fe8a-4e47-ad85-f42268278213)
</details>

<details>
<summary>
2.37 Validez le nom de domaine en appuyant sur "Next"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/0a4d9b28-e0ea-4063-aebc-ce8bbcb037ae)
</details>

<details>
<summary>
2.38 Validez l'emplacement de la base de données en appuyant sur "Next"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/0ec6167c-4279-41c5-ac8c-f77bc76b05e3)
</details>

<details>
<summary>
2.39 Validez les options en appuyant sur "Next"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/fc325818-e782-4c52-96de-3a260e91f025)
</details>

<details>
<summary>
2.40 Patientez le temps que le checking se fasse et cliquez sur "Install" afin de confirmer l'installation
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/093914e1-227f-4e26-b4c3-1159487eb6cd)
</details>

<details>
<summary>
2.41 Le serveur va ensuite redémarrer automatiquement après vous avoir avertis
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/64c79a16-ae32-4778-9dc5-4b03c9340f11)
</details>

<details>
<summary>
2.42 Pour vérifier l'installation, vous pouvez utiliser ces commandes dans l'invite de commande : 

```
dcdiag
```

```
dcdiag /test:DNS
```
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/5fadbbf4-e188-4a8d-ab69-ffc8d72c2e90)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/9963c0c6-cc60-4a3e-893f-0293de7d654a)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/97e6f35c-670c-4313-8fcf-77a7d9ac6000)
</details>

<details>
<summary>
2.42 Pour explorer les différentes consoles (DHCP et DNS par exemple) Dans Server Manager et cliquer sur chacune d'elle en haut à gauche en dessous du menu Dashboard
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/41b0c6e1-81cd-4b85-8d5e-f36b9dd34a43)
</details>

## 3. Installation des autres VMs

Il faudra également installer une VM Windows qui servira de poste client, et une VM Linux qui servira ultérieurement pour le monitoring.

### 3.1 Installation de la VM client Linux : 
<details>
<summary>
3.1.1 Créez une nouvelle VM dans le menu de l'ESXi
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/83b54a8d-5699-447b-953d-28d2cd968def)
</details>

<details>
<summary>
3.1.2 Suivez les mêmes étapes que pour la VM précédentes en prenant l'iso correspondant dans le datastore iso.

REMARQUE: Nous créons bien des VM client mais les iso qui nous ont été fournis sont des iso de serveur.
Ne soyez donc pas étonnés de voir des images de serveurs dans les captures suivantes. 
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/c57fc3a4-199d-447b-bd76-2cd18ff50668)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/e57f78e5-f5a7-4894-9cb8-5244c6423395)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/5ca15cb3-b8ec-4220-b2a2-8a7e5647ee24)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/26515e3f-27b6-4dd5-9ac2-3d78180dc072)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/8bbcbe08-9570-4793-bdd6-8b38d5ab8d3b)
</details>

<details>
<summary>
3.1.3 Une fois la VM linux installée, vérifiez qu'elle fonctionne en la sélectionnant et en l'allumant en appuyant sur "mettre sous tension" 
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/6151fc28-851b-42fb-a643-427e633b033f)
</details>

<details>
<summary>
3.1.4 Vous pouvez éteindre éteindre la VM en cliquant sur "Mettre hors tension"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/6d70c2b0-94f4-452e-b414-1f2c1df09ce2)
</details>

### 3.2 Installation de la VM client Windows : 
<details>
<summary>
3.2.1 Créez une nouvelle VM dans le menu de l'ESXi en cliquant sur "créer/enregistrer une machine virtuelle" et suivez les mêmes étapes que précédemment
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/240b2ccf-498e-4ac9-83ee-b3826cec1614)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/89995609-f364-49f8-9a64-12502eb271a2)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/09ed0a59-646a-4864-bb24-d31c834006e8)

Attention : Choisissez bien le datastore créé pour contenir les VM

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/ab966c86-cb7e-4bcf-9e98-7c1842f27da4)
</details>

<details>
<summary>
3.2.2 Provisionnez votre VM et ensuite vérifiez que la VM fonctionne en choisissant le disque de démarrage et patientez jusqu'à l'apparition de l'écran suivant avant de l'éteindre en appuyant sur "mettre hors tension
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/e2c071f0-170a-44c2-a87e-765684d44c5a)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/ec40ff93-5949-40c9-ba8d-39aafca868e3)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/ffc323c2-98be-49dd-b8af-2212a8385fff)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/691f91a1-0f03-415f-981f-351093f5b2c4)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/10ff454d-f90a-42f6-ba9e-aa7a7168f687)
</details>

<details>
<summary>
3.2.3 Une fois arrivez à cet écran, vous pouvez éteindre la VM.
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/1be82183-6d6a-4d20-9f53-2162ed483159)
</details>

## 4. Questions

### 4.1 Qu’est ce qu’une Organisational Unit (OU)? A quoi ça sert?
Les unités d'organisation (UO) au sein d'un domaine géré par Active Directory Domain Services (AD DS) servent à regrouper de manière logique divers objets tels que des comptes d'utilisateurs, des comptes de service ou des comptes d'ordinateur. Ces UO permettent également l'attribution d'administrateurs spécifiques ainsi que l'application de stratégies de groupe, ce qui facilite le paramétrage de configuration ciblés. Deux UO intégrées sont comprises dans les domaines gérés par Domain Services :

"Ordinateurs AADDC" : regroupe les objets ordinateur associés à tous les ordinateurs joints au domaine géré.
"Utilisateurs AADDC" : inclut les utilisateurs et les groupes synchronisés à partir du locataire Microsoft Entra.
 _[1]_
 
_Au sein d’un domaine, les objets (représentants des utilisateurs, des groupes, des contacts, des ordinateurs, etc.) sont organisées au sein d’Unité Organisationnelle ou OU (Organizational Unit), un peu comme les dossiers du système de fichiers permettent d’organiser les fichiers._ [2]

### 4.2 Qu’est-ce qu’une GPO? A quoi ça sert?
Une stratégie de groupe, appelée également GPO pour Group Policy Object, est un ensemble d'outils inclus dans Windows Server. Son rôle principal est de permettre aux équipes informatiques de simplifier la gestion de l'environnement utilisateur et la configuration des appareils en centralisant l'application de diverses politiques.

Chacune de ces stratégies comporte ses propres paramètres, préalablement définis par l'administrateur système, et ces paramètres sont  appliqués à différents postes de travail, serveurs ou utilisateurs. 

Les stratégies de groupe permettent d'assurer une uniformité de configuration à travers les diverses machines d'un parc informatique ainsi que dans l'environnement utilisateur. Elles peuvent être utilisées pour appliquer des paramètres à la fois sur Windows lui-même et sur l'utilisateur directement, impactant son environnement et sa session.

Ces stratégies sont appréciées des services informatiques car elles permettent de gagner du temps lorsqu'il faut effectuer des modifications à l'échelle d'un groupe de postes. En effet, les nouveaux paramètres vont être spécifiés dans une GPO et appliqués aux postes clients, évitant ainsi de procéder manuellement à des changements sur chaque poste individuellement. De plus, on peut facilement modifier les configuration. [3]

### 4.3 Dans les User Groups, 
#### 4.3.1 quelle est la différence entre un Security Group et un Distribution group? 
* Un Seurity Group ou groupe de sécurité permettent de donner des droits sur des ressources domaines
* Un Distribution group ou groupe de distribution n'est utile que si on installe un serveur mail (le groupe possède alors une adresse de mail, et tout message envoyé au groupe est distribué à tous ses membres). 
[2]
#### 4.3.2 Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope? 
Les groupes possèdent différents niveaux de portée, appelés Group Scope, au nombre de trois. Ces distinctions sont importantes au sein d'une forêt comportant plusieurs domaines :

* Domain-local group (DLG) : peut contenir des utilisateurs ainsi que des groupes global/universal de tous les domaines de la forêt. Cependant, ses droits d'accès se limitent aux ressources du domaine dans lequel ils ont été définis.
* Global group (GG) : n'inclut que des utilisateurs et des groupes global/universal de leur propre domaine. Néanmoins, il peut être utilisé pour attribuer des droits sur des ressources présentes dans tous les domaines de la forêt.
* Universal group : peut rassembler des utilisateurs et des groupes provenant de tous les domaines et autorise l'accès aux ressources dans l'ensemble des domaines. [2]

## 5. Bibliographie

* [1] Justinha, alexbuckgit, MicrosoftGuyJFlo, DCtheGeek, iainfoulds, et davidmu1, [« Créer une unité d’organisation (UO) dans un domaine managé Microsoft Entra Domain Services »](https://learn.microsoft.com/fr-fr/entra/identity/domain-services/create-ou). Consulté le: 1 novembre 2023. [En ligne]. 
* [2] I. Batugowski, [« Active Directory »](https://moodle.ephec.be/mod/resource/view.php?id=438723), Haute-école Ephec, PDF sur l'Active Directory, 2021-2022. Consulté le: 1 novembre 2023. [En ligne]. 
* [3] F. Burnel, [« Qu’est-ce qu’une stratégie de groupe ou GPO ? »](https://www.it-connect.fr/chapitres/quest-ce-quune-strategie-de-groupe-ou-gpo/) Consulté le: 1 novembre 2023. [En ligne].  


