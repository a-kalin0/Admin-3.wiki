# Contexte du TP3

Date : 16 octobre 2023.
Vous trouverez le contenu du TP3 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).

```
Introduction
Dans ce troisième laboratoire, vous allez explorer le service Active Directory.
Laboratoire

1. Prérequis

Pour ce laboratoire, assurez-vous d’avoir un serveur Windows configuré comme indiqué
dans le labo 2, ainsi qu’un poste Windows fonctionnel sur le même subnet.
Assurez-vous d’avoir également pris connaissance du document de présentation de l’Active
Directory rédigé par M. Batugowski, disponible sur le Moodle du cours.

2. Gestion de l’AD avec la console ADUC

Dans le Server Manager de votre serveur Windows, depuis le menu “Tools”, ouvrez la
console “Active Directory Users and Computer”. Elle vous permettra de gérer les objets de
l’Active Directory, à savoir principalement des utilisateurs, des groupes d’utilisateurs et des
machines.
Tout d’abord, vous allez créer des “Organizational Units” (OU), qui sont comme des
“répertoires” d’objets, avec une structure hiérarchique (une OU peut contenir soit des objets,
soit d’autres OUs).
A la racine de votre domaine, il existe déjà des “conteneurs” (builtin, Users, etc.). Ces
conteneurs ne sont pas très pratiques, car ils ont une structure non hiérarchique. Il est
plutôt recommandé d’utiliser des OU à la place. Créez donc trois nouvelles OU :
- utilisateurs
- groupes
- ordinateurs
Créez ensuite un utilisateur à votre nom dans l’OU utilisateurs, puis un groupe “étudiants”
dans l’OU groupes. Ajoutez ensuite votre utilisateur dans le groupe “étudiants”.
A présent, revenez sur votre poste client Windows.
- Configurez-lui le serveur AD comme serveur DNS. Vous devriez alors pouvoir le
retrouver dans la console ADUC du serveur. Déplacez-le dans l’OU “ordinateurs”.
- Vérifiez que vous savez vous connecter sur ce poste client avec votre compte
d’administrateur de domaine : ce dernier est normalement administrateur sur toutes
les machines ajoutées au domaine.

3. Gestion de domaine

● A l’aide des GPO, mettez en place une stratégie unifiée pour les paramètres NTP et
pour une politique de complexité de mots de passe.
● Configurez votre labo pour que le Domain Controller et le poste client soient
joignables en RDP depuis votre poste utilisateur personnel à travers le VPN.

4. Scripting

Afin de faciliter les opérations de gestion des utilisateurs liées à l’Active Directory, vous allez
écrire et mettre en œuvre des scripts permettant d’automatiser une série de tâches
d’administration système.
Deux possibilités s’offrent à vous pour écrire vos scripts :
- Python
- PowerShell
Le premier est polyvalent et interopérable, et vous êtes normalement déjà familiers de ce
langage. Vous pouvez notamment vous intéresser à la bibliothèque “OpenLDAP” et pyad.
Le second, PowerShell, est spécifique à Windows, et bien qu’il ne soit pas utilisable sur
d’autres systèmes, a l’avantage d’être bien intégré à cette plateforme en particulier
Les opérations à automatiser sont les suivantes :
• Sur base d’un CSV dont vous définissez et documentez la structure, créer
automatiquement des comptes utilisateurs Active Directory.
• Sur base d’un CSV dont vous définissez et documentez la structure, désactiver
automatiquement des comptes utilisateurs AD.
• Débloquer facilement le compte d’un utilisateur ayant dépassé le nombre de
tentatives de login erroné.
• Sur base d’un CSV dont vous définissez et documentez la structure, modifier
automatiquement des informations sur des comptes utilisateur.

Automatisation 
Une fois vos scripts réalisés, créez une tâche automatisée sur votre serveur pour que le 
script de création des utilisateurs tourne automatiquement toutes les heures. Ce script devra 
automatiquement récupérer le CSV à un emplacement défini par vos soins et créer les 
utilisateurs définis par ce CSV.

Ressources

Python 
• https://www.python-ldap.org/en/latest/index.html
• https://blog.thomastoye.be/python-ldap-authentication-with-microsoft-active-directory46661bebc483
• https://hub.packtpub.com/configuring-and-securing-python-ldap-applications-part-2/ 
• https://pypi.org/project/pyad/
PowerShell
• https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server2008-R2-and-2008/ee617195(v=technet.10)
• https://social.technet.microsoft.com/wiki/contents/articles/12031.active-directorypowershell-ad-module-properties.aspx
• https://openclassrooms.com/fr/courses/6344196-planifiez-vos-taches-avec-des-script 
s-powershell-sur-windows-server/6527998-automatisez-la-configuration-d-active-dire 
ctory-avec-powershell
• https://www.it-connect.fr/cours/administrer-active-directory-avec-powershell/
Exemples
Vous pouvez trouver deux exemples de scripts ici : https://github.com/shalin-ephec/admin3t/tree/master

5. Délivrables

Configuration AD
Sur le wiki de votre Github, documentez les étapes de configuration de votre Active 
Directory. Le document fourni doit permettre à un informaticien débutant de recréer la 
même infrastructure que vous sans autre ressource que votre document. 
Scripts
- Chaque script doit être disponible sur votre repository Github. Le code doit être 
conforme aux bonnes pratiques vues dans vos cours de programmation (propreté, 
nommage des variables, commentaires, ...).
- Si des aides à la programmation ont été utilisées, référencez-le explicitement et 
détaillez cet usage. 
- L’utilisation de chacun de vos scripts et des fichiers CSV d’input doit être clairement 
documentée dans des procédures sur votre Wiki 
- Une procédure pour créer de nouveaux utilisateurs en utilisant le script automatisé
doit être écrite et disponible sur votre repository.

```
# Documentation  

## Démarche à suivre

### 1. Gestion de l’AD avec la console ADUC

<details>
<summary>Dans le Server Manager de votre serveur Windows, depuis le menu “Tools,  ouvrez la console “Active Directory Users and Computer”.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/d73df41a-b8c0-4940-88f7-63fb08024bde)

</details>

<details>
<summary>
Créez trois nouvelles “Organizational Units” (OU) :
utilisateurs - groupes
ordinateurs</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/401f99bd-1aa9-4aa7-b648-b6a91c7e2a5d)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/71d9d917-8d77-4414-920e-0fda96d30497)

</details>

<details>
<summary>On voit bien nos 3 OU nouvellement créés</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/f3ac4603-a39b-432c-a5e0-55e3d0a2a8f4)

</details>

<details>
<summary>Créez ensuite un utilisateur à votre nom dans l’OU utilisateurs</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/ff49ac1a-462b-45b7-a9ee-e0ca3bfaaefc)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/33b3ee7c-bc07-4bbd-8995-2758a412d977)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/604b4abb-1a60-4aad-a480-76bbfb48437a)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/a201489c-1881-47a4-8181-3a6aa6511e2c)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/c83c2995-c80b-411d-83f2-9cad302c7792)

</details>

<details>
<summary>On créé un groupe “étudiants” dans l’OU groupes</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/16a512c9-d172-48bc-b098-5cb32155801a)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/82eec6ca-6332-4a0a-9d2a-6b99d2668d49)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/1fc34b9e-69dd-4aa6-b512-2c03187e304e)

</details>

<details>
<summary>Ajoutez ensuite votre utilisateur dans le groupe “étudiants”.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/68003c8a-7097-4056-bcf7-b44c18788746)

</details>

<details>
<summary>Cliquez sur "advanced"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/4fb7dec7-b2c5-4318-b011-9fc77991ca1b)

</details>

<details>
<summary>Tapez le nom de votre groupe (étudiants dans notre cas) dans le champs situé à coté de starts with.
Cliquez ensuite sur Find nowpuis sur OK</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/f20b037f-2f79-47e9-87f3-c2b39d25fe5c)

</details>

<details>
<summary>Vous devrez voir ce message de confirmation apparaitre à l'écran</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/b46852cd-af5c-45a0-8b0e-005ea4b145f3)

</details>

<details>
<summary>Configurez lui le serveur AD comme serveur DNS</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/289b7a02-f5f7-424e-96e7-1cbb65d352d8)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/7b573e02-f616-4b7e-b907-0e541b5b72c7)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/96c69e45-59fd-4c70-bafc-748bf5f02ac1)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/10651355-5211-441a-8191-929cbbc79c70)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/413cbbeb-e013-440e-9817-6378c87c4236)

</details>

<details>
<summary>Vous devriez alors pouvoir le retrouver dans la console ADUC du serveur.</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/bf36bd99-b5c7-4cc0-9bd1-ac3500196b51)

</details>

<details>
<summary>Allez dans le menu domain controller</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/3ea2ea48-cb07-4b71-9d08-e377087e4281)

</details>

<details>
<summary>Faite un glisser-déposer du "computer" vers l'OU "ordinateurs</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/77e13b67-d0ce-4c96-b2b7-706859fb90d4)

</details>

<details>
<summary>Vous pouvez constater que le serveur AD a bein été déplacé dans l'OU computer"</summary>

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/43a0d6ea-d909-4974-8262-897a3400d3b6)

</details>
## Sources