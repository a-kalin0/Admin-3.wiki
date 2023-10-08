# Contexte du TP1

Date : 25 Septembre 2023.  

Vous trouverez le contenu du TP1 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).  

Dans ce premier TP, nous avons découvert l'hyperviseur ESXI et avons configuré une petite infrastructure réseau.

# Documentation de l'infrastructure

Si vous suivez les différentes étapes, vous devriez être capable de vous en sortir sans autre ressources que ce wiki. Bon amusement :) !

<details>
<summary>1. Installation de l'hyperviseur VMWARE ESXI dans une VM en local</summary>  

## Installation de l'hyperviseur VMWARE ESXI dans une VM en local

1.1 **Lancer VMWare et cliquer sur “create a new Virtual Machine”**
  
<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/83686788-e8a0-4310-9a0f-0e46bc09f8bc)
</details>

1.2 **Sélectionner l’image “VMware-VMvisor-Installer-7.0U3n-21930508.x86_64.iso” après avoir cliquer sur “Browse”**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/46d89646-5f97-487a-ac45-5453837f414d)
</details>

1.3 **Renommer si vous le souhaitez votre machine virtuelle et choisissez la location de votre machine virtuelle. Puis cliquez sur “Next”**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/866cde7e-36d0-448e-8815-daf4f68976d7)
</details>

1.4 **spécifier la taille logique à donner au disque (142 Go)
Remarque : choisissez bien la seconde option “Split virtual disk into multiples files”** 

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/a5fbe961-bfd7-422d-a293-d2c5efe292b8)
</details>

1.5 **Une fois arrivé sur cette page, vous pouvez cliquez sur “Finish”**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/89ca65dd-821c-48d3-8f36-957cca5eb383)
</details>

1.6 **La machine virtuelle va se lancer et il chargera l'installation de ESXi**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/d4595f44-28ed-43c7-9fa0-ee810462af2a)
</details>

1.7 **Une fois l’installation terminé, ESXi va démarrer ses services** 

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/dd27d944-889e-4b62-9c53-810d26c706ed)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/37853a64-3af2-49d5-b83b-219b65827b1a)
</details>

1.8 **Ensuite, il demandera de choisir un disque pour l’installation.
Sélectionnez le disque que vous avez configuré précédemment et ensuite appuyez sur “Enter” pour continuer.**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/41a17d12-214e-4da8-8311-38b1aac17ddc)
</details>

1.9 **Sélectionnez le clavier approprié à votre PC**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/5a1c5cb3-9d6a-4d68-a87a-7eea5788de3f)
</details>

1.10 **Choisissez un mot de passe pour le root + Remarque**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/7fa9b8f3-f37f-474f-a9cd-d881f3357c51)

Attention, les paramètres du claviers peuvent être différents de ceux de l’OS hôte, ce qui veut dire que le mot de passe possédera peut-être d’autres caractères que ceux souhaités. 
Pour éviter cela, ce qui vous bloquera pour les étapes suivantes, appuyez sur F12 et retapper bien le mot de mot de passe dans le champ “login Name” afin de vérifier que celui-ci est bien correct. Dans notre cas, le signe “@” avait été remplacé par un “_”...  

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/107287d0-6377-4133-8842-6f5be4c9f9d1)
</details>

1.11 **Confirmer l’installation en appuyant sur la touche F11**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/174c7e38-403e-4fb1-995a-f3a5d5150729)
</details>

1.12 **Redémarrer la VM en en choisissant l’option “Remove the installation media before rebooting” et appuyez sur enter.**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/5d77098e-9dd1-4907-9326-f468bca56e84)
</details>

1.13 **Une fois la VM redémarrée , vous devrez arriver sur cette page et aller sur l’adresse IP qui est indiqué (pour notre cas sur “https://192.168.108.139/”) sur le navigateur de la machine hôte. (ne pas oublier le “/” à la fin, sinon le site est inaccessible).**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>
</details>

***

<details>
<summary>2. Installation de 2 VMs centos 7 ainsi que les packages appropriés pour leur rôle respectifs</summary>

## Installation de 2 VMs centos 7 ainsi que les packages appropriés pour leur rôle respectifs

2.1 **Une fois l’adresse IP entrée dans votre navigateur, vous devez arriver sur cette page et vous connecter avec les mêmes identifiants que ceux créés à l’étape précédente.
Si vous n’arrivez pas à vous connecter, vérifiez bien que vous avez correctement tapé le bon mot de passe. Si la connexion ne fonctionne toujours pas, il est probable que vous ayez tapé un mot de passe différent de celui souhaité. Dans ce cas-là, recommencer l’étape précédente de création de mot de passe.**
  
<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/83686788-e8a0-4310-9a0f-0e46bc09f8bc)
</details>

2.2 **Comme le site de connexion à ESXi n’est pas sécurisé par le protocole HTTPS, cet avertissement apparaîtra lors de la connexion. N’en tenez pas compte et continuez la procédure.**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/46d89646-5f97-487a-ac45-5453837f414d)
</details>

2.3 **Quand vous êtes connecté, vous arriverez sur cette page**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/866cde7e-36d0-448e-8815-daf4f68976d7)
</details>

2.4 **Cliquez ensuite sur Enregistrer une VM** 

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/a5fbe961-bfd7-422d-a293-d2c5efe292b8)
</details>

2.5 **Une fois ici, cliquez sur “Explorateur de banque de données”**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/89ca65dd-821c-48d3-8f36-957cca5eb383)
</details>

2.6 **Sélectionnez le répertoire que vous avez créé précédemment **

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/d4595f44-28ed-43c7-9fa0-ee810462af2a)
</details>

2.7 **On peut maintenant créer une machine virtuelle, cliquez sur “Créer/Enregistrer une machine virtuelle”** 

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/dd27d944-889e-4b62-9c53-810d26c706ed)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/37853a64-3af2-49d5-b83b-219b65827b1a)
</details>

2.8 **Donnez lui un nom, l’OS “Centos 7” et un disque de stockage**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/41a17d12-214e-4da8-8311-38b1aac17ddc)
</details>

2.9 **Une fois la configuration terminé, Il est possible que vous avez ce message d’erreur**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/5a1c5cb3-9d6a-4d68-a87a-7eea5788de3f)
</details>

2.10 **Si vous avez ce problème, vous devez aller dans les settings de votre machine virtuelle VMware Player pour ajouter un espace de stockage supplémentaire.
allez sur l’onglet “player” → “Manage“-->”Virtual Machine Settings”**

<details>
  <summary>Cliquez pour voir l'image</summary> 

</details>

2.11 **Ensuite cliquer sur “Hardware” et puis allez cliquer en bas sur “add” → “Hard Disk” → “next”**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/174c7e38-403e-4fb1-995a-f3a5d5150729)
</details>

2.12 **Dans la fenêtre qui s’affiche, sélectionnez SCSI qui est l’option recommandée puis “next”**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/5d77098e-9dd1-4907-9326-f468bca56e84)
</details>

2.13 **Selectionnez “Create a new virtual disk”**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

2.14 **Choisissez une taille de stockage suffisant (par exemple 48 GB)**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

2.15 **Et cliquez sur “Finish”**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

2.16 **Une fois cela fait, vous devez redémarrer votre VM pour activer  les modifications**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

2.17 **Une fois la VM redémarrée, retournez sur le site pour augmenter la capacité**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

2.18 **Sélectionnez l’espace de stockage que vous avez créé précédemment et cliquez sur “suivant”**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

2.19 **Vous devrez plus d’avoir d’erreur en arrivant sur cette partie
Cliquez dans l’onglet “Lecteur de CD/DVD 1” et choisissez le fichier iso qui s’affiche.**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

2.20 **Cliquez sur “Terminer” pour créer la machine virtuelle**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

### Installation de Centos7

**Choisissez une des machines virtuelles et procéder à l’installation.
Important : Activez bien la connexion dans la partie “Réseau et nom d’hôte” car sinon, cela posera problème pour la suite**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

**cliquez sur “Destination de l’installation” afin de choisir la VM de VMWare**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

**Choisissez un nom d’utilisateur et un mot de passe**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

**Une fois fait, vous pouvez refaire les mêmes étapes pour votre seconde machine virtuelle qui sera le serveur et votre troisième, le routeur.
Activez bien “ethernet” pour le serveur et pour le routeur :** 

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

**Ensuite redémarrer la VM:** 

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

### Installation des packages

**Pour le client : Passez en Super utilisateur en tapant dans l'invite de commande “su -” et entrez le mot de passe.**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

**Ensuite avant de continuer, vérifiez votre connectivité vers internet, sinon, vous serez bloqué par la suite.**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

**Tapez la commande “Yum install net-tools” afin d'installer les outils nécessaires pour la suite.**

<details>
  <summary>Cliquez pour voir l'image</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>

**Pour tester la connection avec le serveur, il faut installer un navigateur web pour ce faire taper cette commande “yum install lynx” Pour le serveur : Le serveur devra héberger un site web pour cela il faut installer un serveur web en tapant cette commande “yum install httpd”
Pour le démarrer le service taper cette commande “systemctl start httpd”**

</details>

***

<details>

<summary>3. Configuration du vswitch de l'hyperviseur afin d'avoir 2 ports groups (VLANs)</summary>

## Configuration du vswitch de l'hyperviseur afin d'avoir 2 ports groups (VLANs)

</details>

***

<details>

<summary>4. Création d'une 3e VM qui servira de routeur entre les 2 ports groups</summary>

## Création d'une 3e VM qui servira de routeur entre les 2 ports groups

</details>

***

<details>

<summary>5. Déplacement du client dans un port group</summary>

## Déplacement du client dans un port group

</details>

***

<details>

<summary>6. Déplacement du serveur web dans l'autre port group</summary> 

## Déplacement du serveur web dans l'autre port group

</details>

***

<details>

<summary>7. Affichage de la page web du serveur depuis le client </summary>  

## Affichage de la page web du serveur depuis le client

</details>