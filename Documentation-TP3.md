# Contexte du TP3

Date : 16 octobre 2023.

Vous trouverez le contenu du TP3 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).

Dans ce troisième laboratoire, nous allons explorer le service Active Directory. 

# Documentation  

## Démarche à suivre

### 1. Gestion de l’AD avec la console ADUC

<details>
<summary>1.1 Dans le Server Manager de votre serveur Windows, depuis le menu “Tools,  ouvrez la console “Active Directory Users and Computer”.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/d73df41a-b8c0-4940-88f7-63fb08024bde)

</details>

<details>
<summary>
1.2 Créez trois nouvelles “Organizational Units” (OU) :
utilisateurs - groupes
ordinateurs</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/401f99bd-1aa9-4aa7-b648-b6a91c7e2a5d)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/71d9d917-8d77-4414-920e-0fda96d30497)

</details>

<details>
<summary>1.3 On voit bien nos 3 OU nouvellement créés</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/f3ac4603-a39b-432c-a5e0-55e3d0a2a8f4)

</details>

<details>
<summary>1.4 Créez ensuite un utilisateur à votre nom dans l’OU utilisateurs</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/ff49ac1a-462b-45b7-a9ee-e0ca3bfaaefc)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/33b3ee7c-bc07-4bbd-8995-2758a412d977)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/604b4abb-1a60-4aad-a480-76bbfb48437a)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/a201489c-1881-47a4-8181-3a6aa6511e2c)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/c83c2995-c80b-411d-83f2-9cad302c7792)

</details>

<details>
<summary>1.5 On créé un groupe “étudiants” dans l’OU groupes</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/16a512c9-d172-48bc-b098-5cb32155801a)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/82eec6ca-6332-4a0a-9d2a-6b99d2668d49)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/1fc34b9e-69dd-4aa6-b512-2c03187e304e)

</details>

<details>
<summary>1.6 Ajoutez ensuite votre utilisateur dans le groupe “étudiants”.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/68003c8a-7097-4056-bcf7-b44c18788746)

</details>

<details>
<summary>1.7 Cliquez sur "advanced"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/4fb7dec7-b2c5-4318-b011-9fc77991ca1b)

</details>

<details>
<summary>1.8 Tapez le nom de votre groupe (étudiants dans notre cas) dans le champs situé à coté de starts with.
Cliquez ensuite sur Find nowpuis sur OK</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/f20b037f-2f79-47e9-87f3-c2b39d25fe5c)

</details>

<details>
<summary>1.9 Vous devrez voir ce message de confirmation apparaitre à l'écran</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/b46852cd-af5c-45a0-8b0e-005ea4b145f3)

</details>

<details>
<summary>
1.10 Configurez lui le serveur AD comme serveur DNS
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



</details>

<details>
<summary>
1.11 Vous devriez alors pouvoir le retrouver dans la console ADUC du serveur
</summary>

</details>




## Sources