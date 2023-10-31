# Contexte du TP2

Date : 9 Octobre 2023.

Vous trouverez le contenu du TP2 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).

Dans ce second laboratoire, nous allons exploiter notre hyperviseur ESXi pour y installer un Windows Server et y configurer plusieurs services. 

# Documentation de l'infrastructure

## 1. Prise en main de l'ESXi1 du groupe

### 1.1 Accès à l’ESXi :

<details>
<summary>
1.1.1 Pour commencer ce TP, on va installer un VPN (OpenVPN)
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
1.1.9 Vous pouvez lancer la machine virtuelle et une fois arrivez sur cette page. Entrer votre mot de passe pour vous connecter et laissez "root" pour le login name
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
1.1.12 On peut maintenant accéder à l’interface de gestion de l’ESXi depuis un navigateur à l'adresse suivante "172.31.202.21" (pour nous) et le mot de passe par défaut est “Test1234!”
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

### 1.2 [NEW] Modifier hostname et iqn:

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

Pour que vos VMs possèdent les bons VLANs IDs, on va configurer le Port Group correspondant dans notre ESXi.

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
2.1 Pour installer notre serveur Windows sur notre ESXi. On va d’abord créer une machine virtuelle en cliquant sur “Créer/Enregistrer une VM” et on va lui donner : 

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
2.2 Veuillez a bien choisir le datastore 1 pour installer les VM et vous pouvez continuer l'installation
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
2.4 Avant de lancer la machine virtuelle, on va installer VMware Tools afin de faciliter l’intégration
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/ce1b0e03-dd3e-4e47-9b85-5ae90d6dc095)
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