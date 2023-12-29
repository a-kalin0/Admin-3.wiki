# Contexte du TP3

Date : 16 octobre 2023.

Vous trouverez le contenu du TP3 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).

Dans ce troisième laboratoire, nous allons explorer le service Active Directory. 

# Documentation  

## Marche à suivre

### 1. Prérequis

Pour ce TP3, assurez-vous d’avoir un serveur Windows configuré comme indiqué dans le TP2, ainsi qu’un poste Windows fonctionnel sur le même subnet. 

REMARQUE : 
Avant de commencer, assurez-vous d'avoir un pool DHCP fonctionnel.
Pour ce faire, suivez les étapes suivantes: 

<details>
<summary>1.1 Allez sur le serveur dans le _server manager_ --> DHCP --> dhcp manager</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/c4a29948-932d-4ea6-a2ca-4e1f39cc9932)

</details>

<details>
<summary>1.2 Double-cliquez sur ipv4 ds le menu de gauche</summary>
Ensuite faite un clique droit et cliquez sur _new scope_

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/6f4a8bd0-d1ab-4781-a250-0aedc7a7666c)

</details>

<details>
<summary>1.3 Suivez les indications affichées à l'écran :</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/9dddd56a-73c2-409d-9414-95dbcefea389)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/7da6a2d1-43df-41b2-8ed8-6ef6b6f8a145)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/a1cf846b-fde9-4442-935f-0b67ab91eaeb)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/2f1e9962-0f26-48b2-a4eb-2535e0a9ee8d)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/4d8b7e18-c6e8-40aa-939a-65e6a70af088)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/c40cb43d-2247-4a3c-b626-376592e0920b)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/2b7db3e9-1dc2-4ce4-a44e-9d687624fef6)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/fef6f6dc-3e05-4cd9-ad71-fea55b7d2028)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/a29e40e1-c6db-4eb9-a675-e34fcb4626d9)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/305cd236-d56f-4258-a9f7-4ef14debd696)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/07e4330f-f97e-45f3-a986-c00ee77ee7f5)

</details>

<details>
<summary>1.4 Ensuite, retournez sur le client et cliquez sur _Non_ afin de ne pas partager les infos du client avec le réseau.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/b2c7f553-2b31-4687-9dfe-5623ade91f74)

</details>

<details>
<summary>1.5 Dans la console (tapez cmd dans la barre de recherche), on voit bien que le client a reçu une adresse ip par dhcp et qu'il est dans le même domaine en tapant la commande ipconfig /all </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/8fce2895-cf48-4b98-a3e7-7f64e7520bb1)

</details>

1.6 Maintenant, nous allons ajouter le client au domaine afin que l'administrateur puisse prendre le contrôle du client par la suite.
<details>
<summary>1.6.1 Allez dans l'explorateur de fichier, et cliquez sur le menu de droite sur "this pc"--> properties</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/a2e6504f-42fe-4bc3-ac0c-47ada9fbbb3b)

</details>

<details>
<summary>1.6.2 Descendre en bas à droite et renomez le pc en cliquant sur Rename this PC (advanced)</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/a9a6d7d3-f250-4724-8ee1-22401625567a)

</details>

<details>
<summary>1.6.3 Mettez lui un nom et cliquez sur Change</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/4963eb97-4bb3-4daf-b17f-69a4b1678ea6)

</details>

<details>
<summary>1.6.4 Cochez l'option Domain et renseignez-y votre nom de domaine (dans notre cas, 3TL2-7.lab)</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/9de37b1c-6347-4dd7-aa1f-573a496297df)

</details>

<details>
<summary>1.6.5 ATTENTION : Dans le champs User name (image 1), mentionnez bien le <ins>User logon name du user de l'OU (image3)</ins></summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/90822647-21dc-4648-978a-a22d6d12b49e)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/c7843f39-de58-4bbc-a8a4-dbc5288c708f)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/a5961a6f-4038-446d-8bb2-15a2f155c8d8)
</details>

<details>
<summary>Sinon, vous aurez le message d'erreur suivant </summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/e83893c7-685f-4361-8df6-a78813139da0)
</details>

<details>
<summary>1.6.6 Vous obtiendrez finalement le message de confirmation suivant :</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/67cd5b44-d46b-4e45-8d5f-69a5a5d2f882)
</details>

<details>
<summary>1.6.7 Le pop-up qui apparait vous annonce que le serveur va redémarrer afin d'appliquer les changements effectués, cliquez sur "ok"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/766eb4e5-a02e-4030-a48d-925149dad33c)
</details>

<details>
<summary>1.6.8 Appuyez sur "restart now" afin de redémarrer le serveur</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/4c3a0acd-a853-42de-8a6e-0466c65a4f35)
</details>

### 2. Gestion de l’AD avec la console ADUC

<details>
<summary>2.1 Dans le Server Manager de votre serveur Windows, depuis le menu “Tools,  ouvrez la console “Active Directory Users and Computer”.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/d73df41a-b8c0-4940-88f7-63fb08024bde)

</details>

<details>
<summary>
2.2 Créez trois nouvelles “Organizational Units” (OU) :
utilisateurs - groupes
ordinateurs</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/401f99bd-1aa9-4aa7-b648-b6a91c7e2a5d)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/71d9d917-8d77-4414-920e-0fda96d30497)

</details>

<details>
<summary>2.3 On voit bien nos 3 OU nouvellement créés</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/f3ac4603-a39b-432c-a5e0-55e3d0a2a8f4)

</details>

<details>
<summary>2.4 Créez ensuite un utilisateur à votre nom dans l’OU utilisateurs</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/ff49ac1a-462b-45b7-a9ee-e0ca3bfaaefc)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/33b3ee7c-bc07-4bbd-8995-2758a412d977)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/604b4abb-1a60-4aad-a480-76bbfb48437a)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/a201489c-1881-47a4-8181-3a6aa6511e2c)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/c83c2995-c80b-411d-83f2-9cad302c7792)

</details>

<details>
<summary>2.5 On créé un groupe “étudiants” dans l’OU groupes</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/16a512c9-d172-48bc-b098-5cb32155801a)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/82eec6ca-6332-4a0a-9d2a-6b99d2668d49)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/1fc34b9e-69dd-4aa6-b512-2c03187e304e)

</details>

<details>
<summary>2.6 Ajoutez ensuite votre utilisateur dans le groupe “étudiants”.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/68003c8a-7097-4056-bcf7-b44c18788746)

</details>

<details>
<summary>2.7 Cliquez sur "advanced"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/4fb7dec7-b2c5-4318-b011-9fc77991ca1b)

</details>

<details>
<summary>2.8 Tapez le nom de votre groupe (étudiants dans notre cas) dans le champs situé à coté de starts with.
Cliquez ensuite sur Find nowpuis sur OK</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/f20b037f-2f79-47e9-87f3-c2b39d25fe5c)

</details>

<details>
<summary>2.9 Vous devrez voir ce message de confirmation apparaitre à l'écran</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/b46852cd-af5c-45a0-8b0e-005ea4b145f3)

</details>

<details>
<summary>
2.10 Configurez lui le serveur AD comme serveur DNS
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/5691885a-9277-436d-8f7e-eb712a78fdcf)

Sur la machine serveur --> server manager -->DHCP--> dhcp manager

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/5a83d3ed-747b-4d3b-b4a8-5e0f2245cd0b)

Double-cliquez sur ipv4 dans le menu de gauche

Cliquez sur new scope

Suivez les indications affichées à l'écran

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/663dbd64-bc46-4f7b-8fed-cd91c7aea060)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/e8b841db-5d4a-4f38-96c4-9d0cf199b6ba)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/3d9bf8ed-8d0a-479e-800a-0ba5f2f3ed35)

Définir la plage d'adresse

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/1e245242-6d5f-4f15-a4b4-d5ace812ffa1)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/6c5f6f6a-553a-4ac3-9f30-c8e7f9d13208)

Définir le temps de prêt d'une adresse ip

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/210dc614-0040-4057-a0bb-db2816b91528)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/fdb32a17-ae76-4735-9e24-74392543f3bd)

Cliquez sur finish

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/9d6ba9d2-85b3-4051-8f3c-3331b902d505)

Ensuite, retournez sur le client et cliquez sur Non afin de ne pas partager les infos du client avec le réseau.

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/30bd5ef8-ce9d-495c-813f-3c5c303f9105)

Dans la console (tapez cmd dans la barre de recherche), on voit bien que le client a reçu une adresse ip par dhcp et qu'il est dans le même domaine en tapant la commande ipconfig /all

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/b7446c79-b3cc-4329-a85b-29d945a840fa)

Pour ajouter le client au domaine, allez dans l'explorateur de fichier, et cliquez sur le menu de droite sur "this pc"--> Properties

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/e6fd8235-8ea0-4442-9aba-78f3a872fe0c)

Descendre en bas à droite et renommez le pc en cliquant sur Rename this PC (advanced)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/d8569c09-af11-45b5-8a87-60917fd6ed95)

Mettez lui un nom et cliquez sur Change

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/1f1d75c6-2018-4730-9ad7-c5fcc156f6b6)

Cochez l'option Domain et renseignez-y votre nom de domaine (dans notre cas, 3TL2-7.lab)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/c008372f-c39e-4398-9cf7-eab544907819)

Dans le champs User name, mentionnez bien le  User logon name du user de l'OU qui a été crée auparavant et non le fullname

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/96c1cebb-8eed-4c64-84a9-38e7383a22fa)

Sinon, vous aurez le message d'erreur suivant

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/ecb49221-64a8-4f87-80c8-aee21ae8c925)

Une fois le bon user logon name utilisé vous aurez la page suivante

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/c679bc6f-b0b5-40d2-b7c9-95c296a1a07a)

Cliquez sur ok et puis sur restart now

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/4ec53cb6-2cf2-4fa1-9ca3-1914c33b4921)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/606c5142-4413-4dd6-873b-2d50a5959bae)

</details>

<details>
<summary>
2.11 Vous devriez alors pouvoir le retrouver dans la console ADUC du serveur. Déplacez le dans l'OU "ordinateurs"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/04d07bc9-a818-4633-ab0e-776d3c409ffb)

Pour cela, faites un click droit sur move

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/584f468e-1453-4e39-bf10-5015354653ad)

Cliquez sur l'OU ordinateurs et sur OK pour valider le déplacment.

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/29f04c99-f38c-42f5-9ecd-a47e981f2405)

</details>

<details>
<summary>
2.12 Vérifiez que vous savez vous connecter sur ce poste client avec votre compte d’administrateur de domaine : ce dernier est normalement administrateur sur toutes les machines ajoutées au domaine.
</summary>

Retournez ensuite sur le client et cliquez sur "other user" qui est apparu.

Dans le champs user name, mettez celui affiché lors de la connexion sur le serveur (second screen).

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/fa947911-502f-4772-bfd0-090995deb987)
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/b8493a0d-22ac-4542-90f2-3ecdea30b727)

Mettez ensuite votre mot de passe du serveur.
![image](https://github.com/a-kalin0/Admin-3/assets/71372332/f9edcdf9-99ee-49c2-9b31-8c8b78940b6d)

</details>

### 3. Gestion de domaine

3.1 A l’aide des GPO, mettez en place une stratégie unifiée pour les paramètres NTP.

<details>
<summary>3.1.1 Tappez "gpmc.msc" dans la barre de recherche du serveur et clquez sur  le document Bash "gpmc.msc"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/6a791a27-bb52-4816-9180-018ca4f72b9b)

</details>
<details>
<summary>3.1.2 Déroulez le menu "Forest : 3TL2-7.lab", déroulez le sous-menu "Domain", puis déroulez "3TL2-7.lab"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/2b9b9bf0-971c-43e2-b965-062a94fa92fa)

</details>
<details>
<summary>3.1.3 Faites un clic droit sur les OU que vous avez créé précédemment.</summary>
Tout d'abord, cliquez sur l'OU "groupes" --> Create a GPO in this domain, and Link it there

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/a88624ed-2ab3-42ce-9c5a-2df1abd52b43)

</details>
<details>
<summary>3.1.4 Nommez le GPO que vous êtes en train de créer</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/93c83366-0e60-44c8-ac1c-3d62a11ab012)

</details>
<details>
<summary>3.1.5 Elle apparait ensuite dans la liste de GPO</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/315406ad-a83b-44ff-9855-5eb949e4df5b)

</details>
<details>
<summary>3.1.6 Ensuite cliquez successivement sur Computer Configuration--> Polities --> Administrative Templates -->System--> sclller vers le bas jusque Windows Time Services --> Time Providers --> Configure Windows NTP Client</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/78425bec-fc4d-457c-b00d-f4a7775146b5)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/048512aa-9fc8-4ac4-b2f1-9f703237b796)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/8f889e88-11ea-4795-83ae-2507e08c527e)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/e5c72bc9-308c-4c29-a87a-6c5118acf835)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/87e4838b-d0c1-45f4-8aeb-b0a83d759ac5)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/9e0af2a4-84fd-4ea6-aebf-42212bfa8a70)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/a071ad92-19cc-4601-8637-6bb0bd712633)

</details>
<details>
<summary>3.1.7 Cochez l'option "enabled" afin d'activer le client NTP et laissez les valeurs par défaut et appyez sur "Apply" puis "OK"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/3ce99a98-4e08-4284-a7c9-2a788e488029)

</details>
<details>
<summary>3.1.8 Pour les OU ordinateurs et utilisateurs, vous pouvez les liez au GPO nouvellement créé (dans notre cas, GPO groupes) en faisant un clic droit sur chaque OU et en cliquant sur "Link an Existing GPO"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/f556ec05-c177-457d-b0ea-0c08a4d6838a)

</details>
<details>
<summary>3.1.9 Cliquez ensuite sur la GPO créé (GPO groupes)</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/1bb99e62-5163-4275-98cd-daf3baec8180)

</details>

3.2 On va maintenant mettre en place une stratégie unifiée pour la politique de complexité de mots de passe.
<details>
<summary>3.2.1 Recliquez sur "Edit" sur la GPO groupe d'une des OU. La modification sera faites également sur les autres GPO liés.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/338c00cf-e680-4fc3-be6e-f5e0cf9563a9)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/67ceb507-7f5b-4738-89e5-9c662cf7451b)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/242c18c0-a730-43c4-b609-6a058997abec)

</details>
<details>
<summary>3.2.2 Cette fois, cliquez sur "Windows setting"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/7f7f3173-4841-4a04-a36c-f73d54c7c83e)

</details>
<details>
<summary>3.2.3 Allez dans "Security Settings"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/6244f48c-d0c5-4e11-b4c6-73f4be09e4dc)

</details>
<details>
<summary>3.2.4 Ensuite, cliquez sur "Account Policies"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/d905bc93-ac19-4848-8fda-9a84a6ac82a8)
</details>
<details>
<summary>3.2.5 Allez dans "Password Potlicy".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/03c0a4f5-5832-4f5b-ab05-c3c27144c993)

</details>

3.2.6 Vous pouvez choisir les paramètres d'appliquez à votre meilleure convenance.
Pour notre part, nous avons choisis d'appliquer les  paramètres suivants:

 - La taille minimum du mot de passe
<details>
<summary>Cliquez sur "Minimum password length"--> cochez "Define this polity settings" --> ensuite choisissez le nombre de caractère souhaités</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/68ffa1cd-4115-4000-8c15-bb3600391609)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/35adaa52-87db-46d5-a11d-3f25ec4b2669)

</details>
- Les exigences de complexité du mot de passe 
<details>
<summary>  Cliquez sur "Password must meet complexity requirements" </summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/36ef22a5-7250-4714-8e8e-b4353663bb44)

</details>
<details>
<summary> Cliquez également sur Define this polity settings, cochez "enable",vous applliquerez alors les règles prédéfinis dans le sous-menu explain. Ensuite, appuyez sur Apply --> OK</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/7b33fed0-88e4-4aaa-b28b-ad2040d743ce)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/0234e610-0698-41d0-b4f0-57e9fbeecb1b)

</details>
<details>
<summary>Passez ensuite sur le client et allez dans la console (tapper "CMD" dans la barre de recherche)</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/c04fa817-7b0f-4239-ab50-abcd038742aa)

</details>
<details>
<summary>Tapez la commande suivante afin de vérifier que les GPO aient bien été appliqués:</summary>
"w32tm /query /status"
Ici, nous constatons que les 2 machines ne sont pas synchronisées

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/32a0655a-d5d8-4535-a06d-317936b5bf70)

</details>

3.3 Nous allons maintenant configurer le Domain Controller et le poste client qfin qu'ils soient joignables en RDP depuis le poste utilisateur personnel à travers le VPN.
<details>
<summary>3.3.1 Allez dans les paramètres de l'ordinateur dans menu Windows --> settings</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/aa4f4572-d3c3-4a92-b3fb-c5d9b4523fe9)

</details>
<details>
<summary>3.3.2 Allez dans system</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/ff87e55e-f30a-4acb-b7b7-52d22bd46c45)

</details>
<details>
<summary>3.3.3 Descendez ensuite dans le menu de gauche jusqu'à Remote Deskop et cliquez dessus</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/0acf6e24-4ce0-4739-b5ea-9ddd4a80d329)

</details>
<details>
<summary>3.3.4 Mettez le sur ON et confirmez le choix dans le pop up.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/dda4e7d1-d0a7-4f87-9deb-f233ba28e985)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/2cb168e7-1fe5-4bb4-8aef-6fe1636fd1bc)

</details>
<details>
<summary>3.3.5 Vous voyez dans les paramètres que le remote Deskop est maintenant activé sur le serveur.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/4682df4f-de4c-4599-9d68-d72e85ade6c3)

</details>
<details>
<summary>3.3.6 Nous pouvons paramétrer plus d'utiliseurs autorisés à se connecter si nous le souhaitons en cliquant sur "User Account - Select user can remotely access this PC".Ce n'est pas necessaire dans notre cas.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/cbfa9436-d3c3-4282-bc37-d4282a4ccd39)

</details>
<details>
<summary>3.3.7 Afin de configurer les paramètres de groupes locaux, allez dans la barre de recherche et tapez "gpedit.msc"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/e648fb6d-5146-4de3-9f08-8189215ed554)

</details>
<details>
<summary>3.3.8 Allez dans "computer Configuration" --> "Administrative Template"--> "Windows component" (seconde capture écran) --> "Remote Desktop Services" -->"Remote Destop Session Host" --> "Connections" --> "Allow users to connect remotely by using Remote Desktop Services"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/2826f87a-7cd0-44c9-b359-d4a14baaf149)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/7da0406e-7487-4ae8-8911-27229878939f)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/2b8abae9-fdf6-42a7-90df-7141dc3b967a)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/511ac0ee-c5b4-4cf2-96ce-a31bb67aff3c)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/64484734-60cb-494f-b243-a4180b53a37e)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/fee86bfb-a1e5-43b0-b102-109ebebce438)

</details>
<details>
<summary>3.3.9 Activez le paramètre en cochant "enable" puis sur "Apply".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/3cf75047-1625-4b40-a4e8-e77aed9496e0)

</details>
<details>
<summary>3.3.10 Sur votre pc personnel tapez "remote desktop" et cliquez sur "Connexion Bureau A distance".</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/cfaa8c40-4101-43c8-800c-f80e04090569)

</details>
<details>
<summary>3.3.11 Sur ce menu, tapez l'adresse assigné au serveur windows</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/b3696258-c4a3-45bb-a1b8-8db0b3c6c2d2)

</details>
<details>
<summary>3.3.12 Ensuite dans "nom d'utilisateur", tapez votre nom de session d'administrateur et connectez-vous.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/28f63f6f-bdfa-4b1c-b08e-c77d42539651)

</details>
<details>
<summary>3.3.13 Ensuite confirmez la connexion</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/a08e6b18-3b7c-4e1c-bee3-d47c809a0891)

</details>
<details>
<summary>3.3.14 Tapez ensuite votre mot de passe administrateur.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/dd31caeb-623d-4c80-840e-2700264c38cd)

</details>
<details>
<summary>3.3.15 Confirmez de nouveau la connexion.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/bae179c4-dc68-4e9c-96bc-a12276791a87)

</details>
<details>
<summary>3.3.16 Et vous voici connecté au serveur.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/59c8fc8c-6bad-4e53-922b-64a206c86b38)

</details>
<details>
<summary>3.3.17 En répétant les mêmes étapes à partir du point 10 pour se connecter au client en utilisant les informations de connexion du client et vous serez connecté au client.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/92320485/9a65c52c-3473-43a0-a4fd-c0967e0f3fde)

</details>

### 4. Scripting
Afin de faciliter les opérations de gestion des utilisateurs liées à l’Active Directory, nous avons créé et mis en œuvre des scripts permettant d’automatiser une série de tâches d’administration système.
REMARQUE : les scripts visibles dans les captures d'écran ci-dessous ne sont pas les scripts définitif. 
Si vous souhaitez les consultez, veuillez vous référer au scripts posté dans l'onglet _code_ de notre github présent via [ce lien](https://github.com/a-kalin0/Admin-3).

Les opérations à automatiser sont les suivantes :

<details>
<summary>4.1 Sur base d’un CSV créé par nos soins  et dont la structure est documentée, nous avons créé
automatiquement des comptes utilisateurs Active Directory.</summary>

Voici le CSV utilisé : 

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/675676e8-10fd-46b1-b8e0-a0d654574b7d)

Voici notre script également consultable sur notre repository:

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/e46f4d1f-6d6e-4176-ac1b-2ad658f6d15e)

</details>

<details>
<summary>4.2 Sur base d’un CSV créé par nos soins  et dont la structure est documentée, nous avons désactivés
automatiquement des comptes utilisateurs AD.</summary>

Nous avons utilisé le même CSV. 

Voici notre second script également consultable sur notre repository:

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/7a5aa3b0-8efb-4674-86f7-7ee70063abc2)

Nous lançons le script de la même façon que le premier.
</details>

<details>
<summary>4.3 Sur base d’un CSV créé par nos soins  et dont la structure est documentée, nous avons débloqué facilement le compte d’un utilisateur ayant dépassé le nombre de tentatives de login erroné.</summary>

Nous avons utilisé le même CSV. 

Voici notre troisième script également consultable sur notre repository:

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/7a9cefbc-2b27-4bbc-9d22-6fa39552c2e8)

Nous lançons le script de la même façon que les 2 premiers.
</details>

<details>
<summary>4.4 Sur base d’un CSV créé par nos soins  et dont la structure est documentée, nous avons modifié automatiquement des informations sur des comptes utilisateur.</summary>

Voici notre quatrième script également consultable sur notre repository:

![image](https://github.com/a-kalin0/Admin-3/assets/71372332/a1d4abb8-9106-4aaf-bb55-d4006024144d)

Nous lançons le script de la même façon que les 3 premiers.

</details>

### 5. Automatisation

<details>
<summary>5.1 Pour pouvoir Automatisé nos scripts, nous allons créer une tâche automatisée en tapant "Task Scheduler"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/673f1e74-d599-4fcf-8823-c84be8a6ecf5)

</details>

<details>
<summary>5.2 Aller sur "Create basic Task"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/bb07dc92-d908-43fd-8386-5ad4cdbacb6d)

</details>

<details>
<summary>5.2 Donner un nom</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/881a4a5c-30bc-4478-885f-a9002655a0f4)

</details>

<details>
<summary>5.3 Choisissez l'option 'Daily' pour qu'il s'enclenche chaque jour</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/9a793ca4-9edc-46bd-b8d1-61b94069a00a)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/908a001c-965f-4cc5-a3fd-b9d709ffeea9)

</details>

<details>
<summary>5.4 Dans Action "Start a program" et choisissez le chemin d'un de votre script</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/fb557c2c-0e02-4c65-9802-ea8c4c0440e8)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/be16f2b8-5570-4617-9e5f-cc54eea38570)

</details>

<details>
<summary>5.5 Vous pouvez maintenant sur "Finish"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/eb89822b-a6bc-4557-b603-4f61a8e82c30)

</details>

<details>
<summary>5.6 Sur la tache que vous avez créer, faite un clique droit et cliquer sur "Properties"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/c3efb190-9961-4109-9d1f-0ce7939ee129)

</details>

<details>
<summary>5.7 Cliquer sur "Edit"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/baa80805-e2b2-4ac2-bd82-2a5670827e48)

</details>

<details>
<summary>5.8 Changer la durée par "Indefinitely"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/fd31e4d1-6ae6-4c53-9527-982ff0d79418)

</details>

5.9. Refaites de même pour les 3 autres scripts 
