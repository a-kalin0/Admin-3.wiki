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

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/a45191ac-bb20-4c0a-ad14-5b3b1cf69f3c)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/51885f82-d55a-4436-a0cc-d6094ee9f1b2)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/33a44b12-f000-4bce-b6bf-35c29d558163)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/d8308596-41eb-4ee6-925b-bafbf4bb2086)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/5d5e3705-8575-4849-a3db-2afbb4b0b154)
</details>

<details>
<summary>
1.11 Vous devriez alors pouvoir le retrouver dans la console ADUC du serveur
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/d935e005-f700-4bc0-8a7f-8c1238ede1d0)
</details>

<details>
<summary>
1.12 Allez dans le menu "domain controller"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/f29a7f2e-4af8-4885-a5aa-a1975df3cb39)
</details>

<details>
<summary>
1.13 Faite un glisser déposer du "computer" vers l'OU "ordinateurs et cliquez sur 'Yes' pour confirmer
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/4dacad4d-0848-4ef2-b57e-475b9b0bc94d)
</details>

<details>
<summary>
1.14 Vous pouvez constater que le serveur AD a bien été déplacé dans l'OU "computer"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/c86285ee-1667-4b8b-9fe1-953afb58ddc0)
</details>

<details>
<summary>
1.15 pour pouvoir déverrouiller le compte, allez sur le serveur Windows dans l'OU utilisateur --> click droit "Properties" --> Dans l'onglet "account" --> cocher la case "unlock account". cliquez ensuite sur "apply"
</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/9fc716d8-3440-4446-994a-cc7828e9d19e)

![image](https://github.com/a-kalin0/Admin-3/assets/114412816/12785c22-31d6-4fa0-a28a-346cd823ac6e)
</details>

<details>
<summary>
1.16
</summary>


</details>


## Sources