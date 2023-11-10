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
```
# Documentation  

## Démarche à suivre 



## Sources