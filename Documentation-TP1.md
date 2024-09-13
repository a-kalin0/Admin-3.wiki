# Contexte du TP1

Date : 25 Septembre 2023.  

Vous trouverez le contenu du TP1 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).  

Dans ce premier TP, nous avons découvert l'hyperviseur ESXI et avons configuré une petite infrastructure réseau.

# Documentation de l'infrastructure

Si vous suivez les différentes étapes, vous devriez être capable de vous en sortir sans autre ressources que ce wiki. Astuce ! Cliquez sur les triangles en début d'étapes pour afficher les images. Bon amusement :) !

## 1. Installation de l'hyperviseur VMWARE ESXI dans une VM en local

<details>
<summary>
<a href="https://github.com/a-kalin0/Admin-3/wiki">1.1 Lancer VMWare et cliquer sur “create a new Virtual Machine”</a>
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/83686788-e8a0-4310-9a0f-0e46bc09f8bc)
</details>


<details>
<summary>
1.2 Sélectionner l’image “VMware-VMvisor-Installer-7.0U3n-21930508.x86_64.iso” après avoir cliquer sur “Browse”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/46d89646-5f97-487a-ac45-5453837f414d)
</details>


<details>
<summary>
1.3 Renommer si vous le souhaitez votre machine virtuelle et choisissez la location de votre machine virtuelle. Puis cliquez sur “Next”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/866cde7e-36d0-448e-8815-daf4f68976d7)
</details>


<details>
<summary>
1.4 spécifier la taille logique à donner au disque (142 Go)
Remarque : choisissez bien la seconde option “Split virtual disk into multiples files” 
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/a5fbe961-bfd7-422d-a293-d2c5efe292b8)
</details>


<details>
<summary>
1.5 Une fois arrivé sur cette page, vous pouvez cliquez sur “Finish”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/89ca65dd-821c-48d3-8f36-957cca5eb383)
</details>


<details>
<summary>
1.6 La machine virtuelle va se lancer et il chargera l'installation de ESXi
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/d4595f44-28ed-43c7-9fa0-ee810462af2a)
</details>


<details>
<summary>
1.7 Une fois l’installation terminé, ESXi va démarrer ses services
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/dd27d944-889e-4b62-9c53-810d26c706ed)

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/37853a64-3af2-49d5-b83b-219b65827b1a)
</details>


<details>
<summary>1.8 Ensuite, il demandera de choisir un disque pour l’installation.
Sélectionnez le disque que vous avez configuré précédemment et ensuite appuyez sur “Enter” pour continuer.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/41a17d12-214e-4da8-8311-38b1aac17ddc)
</details>


<details>
<summary>
1.9 Sélectionnez le clavier approprié à votre PC
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/5a1c5cb3-9d6a-4d68-a87a-7eea5788de3f)
</details>


<details>
<summary>
1.10 Choisissez un mot de passe pour le root + Remarque
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/7fa9b8f3-f37f-474f-a9cd-d881f3357c51)

Attention, les paramètres du claviers peuvent être différents de ceux de l’OS hôte, ce qui veut dire que le mot de passe possédera peut-être d’autres caractères que ceux souhaités. 
Pour éviter cela, ce qui vous bloquera pour les étapes suivantes, appuyez sur F12 et retapper bien le mot de mot de passe dans le champ “login Name” afin de vérifier que celui-ci est bien correct. Dans notre cas, le signe “@” avait été remplacé par un “_”...  

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/107287d0-6377-4133-8842-6f5be4c9f9d1)
</details>


<details>
<summary>
1.11 Confirmer l’installation en appuyant sur la touche F11
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/174c7e38-403e-4fb1-995a-f3a5d5150729)
</details>


<details>
<summary>
1.12 Redémarrer la VM en en choisissant l’option “Remove the installation media before rebooting” et appuyez sur enter.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/5d77098e-9dd1-4907-9326-f468bca56e84)
</details>


<details>
<summary>
1.13 Une fois la VM redémarrée , vous devrez arriver sur cette page et aller sur l’adresse IP qui est indiqué (pour notre cas sur “https://192.168.108.139/”) sur le navigateur de la machine hôte. (ne pas oublier le “/” à la fin, sinon le site est inaccessible).
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>



## 2. Installation de 2 VMs centos 7 ainsi que les packages appropriés pour leur rôle respectifs



  
<details>
<summary>
2.1 Une fois l’adresse IP entrée dans votre navigateur, vous devez arriver sur cette page et vous connecter avec les mêmes identifiants que ceux créés à l’étape précédente.
Si vous n’arrivez pas à vous connecter, vérifiez bien que vous avez correctement tapé le bon mot de passe. Si la connexion ne fonctionne toujours pas, il est probable que vous ayez tapé un mot de passe différent de celui souhaité. Dans ce cas-là, recommencer l’étape précédente de création de mot de passe.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/59c514e3-b7bc-4111-b94e-f97ceb0af2a5)
</details>


<details>
<summary>
2.2 Comme le site de connexion à ESXi n’est pas sécurisé par le protocole HTTPS, cet avertissement apparaîtra lors de la connexion. N’en tenez pas compte et continuez la procédure.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/8b13dba5-9e79-49c9-a143-b2b3ba05ee21)
</details>


<details>
<summary>
2.3 Quand vous êtes connecté, vous arriverez sur cette page
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/a5231ca5-4f95-43ef-875b-d5770bcf93d2)
</details>


<details>
<summary>
2.4 Cherchez sur la barre de recherche datastore 1. Une fois ici, cliquez sur “Explorateur de banque de données” 
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/d5bef83d-cfa5-4076-93c6-209cc093929f)
</details>


<details>
<summary>
2.5 Cliquez sur "Créer un répertoire"
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/5fe50e76-d9b7-4ce0-ac83-7ed8d75ee00f)
</details>


<details>
<summary>
2.6 Sélectionnez le répertoire que vous avez créé précédemment
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/b2ca3339-7a6d-4429-b4fd-abaf831ad5ae)
</details>


<details>
<summary>
2.7 Cliquez sur Télécharger et sélectionnez l’image Centos7 téléchargée sur votre ordinateur. Cliquez sur Fermer. Allez maintenant dans Machine virtuelle. On peut maintenant créer une machine virtuelle, cliquez sur “Créer/Enregistrer une machine virtuelle”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/c539d747-d3f5-41b3-88a1-4326941f4fb2)
</details>


<details>
<summary>
2.8 Donnez lui un nom, l’OS “Centos 7” et un disque de stockage
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/7d855385-a58b-4a46-a908-c024cf6318b3)
</details>


<details>
<summary>
2.9 Une fois la configuration terminé, Il est possible que vous avez ce message d’erreur
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/8be7bd8c-d98c-413e-8aed-a917e27d47c5)
</details>


<details>
<summary>
2.10 Si vous avez ce problème, vous devez aller dans les settings de votre machine virtuelle VMware Player pour ajouter un espace de stockage supplémentaire.
allez sur l’onglet “player” → “Manage“-->”Virtual Machine Settings”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/119f872a-6c7e-4f0a-b95b-f7876627351d)
</details>


<details>
<summary>
2.11 Ensuite cliquer sur “Hardware” et puis allez cliquer en bas sur “add” → “Hard Disk” → “next”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/2ec8920b-a851-4847-81ba-883728198fb2)
</details>


<details>
<summary>
2.12 Dans la fenêtre qui s’affiche, sélectionnez SCSI qui est l’option recommandée puis “next”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/037210b4-5a63-49c0-b6a0-1542d386aded)
</details>


<details>
<summary>
2.13 Selectionnez “Create a new virtual disk”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/ac99cb64-883a-4434-a0cf-e0cf4bf93385)
</details>


<details>
<summary>
2.14 Choisissez une taille de stockage suffisant (par exemple 48 GB)
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/f78912db-4b53-46d1-a3a8-d885e4c37807)
</details>


<details>
<summary>
2.15 Et cliquez sur “Finish”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/8ed6863f-59c8-4adb-b482-87f75dcf2c7a)
</details>


<details>
<summary>
2.16 Une fois cela fait, vous devez redémarrer votre VM pour activer les modifications
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/72a84f99-b567-447b-906f-eb2be266e327)
</details>


<details>
<summary>
2.17 Une fois la VM redémarrée, retournez sur le site pour augmenter la capacité
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/ee94ffe1-9fd0-4723-9768-82706239940c)
</details>


<details>
<summary>
2.18 Sélectionnez l’espace de stockage que vous avez créé précédemment et cliquez sur “suivant”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/2cfb98b8-6f7e-4c4d-ab48-4466ea2ffae2)
![image](https://github.com/a-kalin0/Admin-3/assets/114411228/197967a6-dbda-4ad8-bdd6-c3e83c31bdb2)
![image](https://github.com/a-kalin0/Admin-3/assets/114411228/15842a6e-2ea1-43d3-8ccc-242a26900137)

</details>


<details>
<summary>
2.19 Vous devrez plus d’avoir d’erreur en arrivant sur cette partie
Cliquez dans l’onglet “Lecteur de CD/DVD 1” et choisissez le fichier iso qui s’affiche.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/e8cd24aa-fc29-4eeb-ba62-ef7b0a33ec39)
</details>


<details>
<summary>
2.20 Cliquez sur “Terminer” pour créer la machine virtuelle
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/a6993322-71cd-4b57-8023-6e41ba90c382)
![image](https://github.com/a-kalin0/Admin-3/assets/114411228/813fa750-3d10-41b9-9fa0-59afdac33ff3)
</details>


### Installation de Centos7


<details>
<summary>
2.21 Choisissez une des machines virtuelles et procéder à l’installation.
Important : Activez bien la connexion dans la partie “Réseau et nom d’hôte” car sinon, cela posera problème pour la suite
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/94c2a90e-1872-494d-9c5a-5e9b9491f398)
</details>


<details>
<summary>
2.22 cliquez sur “Destination de l’installation” afin de choisir la VM de VMWare
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/af099fd2-f38f-499f-88ed-e81dff6a916f)
</details>


<details>
<summary>
2.23 Choisissez un nom d’utilisateur et un mot de passe
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/78bb63b9-e39d-4ddf-b16d-5682f875a5ac)
![image](https://github.com/a-kalin0/Admin-3/assets/114411228/865cd984-acc7-4458-95d9-a76481be9af9)
</details>


<details>
<summary>
2.24 Une fois fait, vous pouvez refaire les mêmes étapes pour votre seconde machine virtuelle qui sera le serveur et votre troisième, le routeur.
Activez bien “ethernet” pour le serveur et pour le routeur
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/6e8fb23b-c4c6-4387-a8e4-5cff0a428ae2)
</details>


<details>
<summary>
2.25 Ensuite redémarrer la VM
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/7a7f9419-b2e6-4cb4-81ba-d1717348e1f3)
</details>


### Installation des packages


<details>
<summary>
2.26 Pour le client :  
Passez en Super utilisateur en tapant dans l'invite de commande “su -” et entrez le mot de passe.  
Puis installer les différents outils qui seront nécessaires en ligne de commande :
  
- yum update  
- yum install net-tools
- yum install bind-utils 
- yum install traceroute 
- yum install nano

Il faudra tester la connectivité vers internet au préalable sinon, vous serez bloqué par la suite.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/e7a522c7-1dd1-4192-be1f-c3c29e89261a)
</details>


<details>
<summary>
2.27 Pour le serveur :  
Le serveur devra héberger un site web pour cela il faut installer un serveur web en tapant cette commande :

```
yum install httpd
```
  
Pour démarrer le service taper cette commande :

```
systemctl start httpd
```

</summary> 
</details>



## 3. Configuration du vswitch de l'hyperviseur afin d'avoir 2 ports groups (VLANs)
 


<details>
<summary>
3.1 Retourner sur le site ESXi et aller dans l’onglet “Mise en réseaux des machines virtuelles” et cliquer sur “Ajouter un groupe de ports”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/dd05ada9-a594-43b0-ac8e-d7ca7f5aef21)
</details>


<details>
<summary>
3.2 Donnez lui un Nom et un ID
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/bbeafa71-f632-420c-a112-26db352c07e2)

Créer 2 ports group, Vlan10 et Vlan20 dans notre cas
</details>



## 4. Création d'une 3e VM qui servira de routeur entre les 2 ports groups


<details>
<summary>
4.1 Créer une troisième machine virtuelle comme pour les 2 autres mais qui fera office de routeur cette fois-ci.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/3d193bd6-27bf-4c03-be1c-1ddc3099cd90)
</details>


<details>
<summary>
4.2 On ajoute 2 adaptateurs réseau qui permettra de communiquer entre les Vlans
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/b6f61835-88be-41bf-9477-d604ab22e219)
</details>


<details>
<summary>
4.3 Pour activer le routage IP sur centos vous pouvez ajouter la ligne “net.ipv4.ip_forward = 1” dans le fichier /etc/sysctl.conf.  
Si cette ligne existe déjà avec la valeur mise a ‘0’, changez la valeur.  Enregistrez vos modifications et fermer le fichier.
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/60a7ad46-9835-470a-a462-f2d29ce41db9)
</details>
 

<details>
<summary>
4.4 Lancez la commande sysctl -p /etc/sysctl.conf
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/c46684c2-02aa-43d4-8151-7d557b6f16b4)
</details>

 
<details>
<summary>
4.5 Redémarrez le service network service network restart
</summary>
</details>


## 5. Déplacement du client dans un port group
 

<details>
<summary>
5.1 Aller dans les paramètres de la machines virtuelle “Client” et sélectionner “Vlan10” dans “Adaptateur réseau 1”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/6c8e1fd2-44da-449c-abb2-66a13b0bc4e2)
</details>


<details>
<summary>
5.2 Ensuite entrer dans la machine virtuelle et taper la commande “mntui”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/60e3b757-13c4-4ba7-8765-21991554f9a2)
</details>


<details>
<summary>
5.3 Sélectionner “modifier la connection” => “ens192” => “modifier”
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/63f39173-8fb8-43da-b054-8ed377703a07)
</details>


<details>
<summary>
5.4 On va mettre l’adresse 192.168.10.1/24 dans ipv4 et mettre 192.168.10.254 pour la passerelle
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/1b588665-edac-4356-a1ba-c3f160118be2)
</details>


## 6. Déplacement du serveur web dans l'autre port group


<details>
<summary>
6.1 Répétez la même opération que le point 5 sur le serveur en choisissant le Vlan20 et en mettant l’adresse 192.168.20.1/24 dans ipv4 et 192.168.20.254 pour la passerelle
</summary> 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/f19bf926-92f7-49f2-a042-284d41fd298c)
</details>


## 7. Affichage de la page web du serveur depuis le client

<details>
<summary>
7.1 On va tout d’abord aller sur le routeur et configurer les adresses ips sur les interfaces avec la commande “mntui”.  
Il ne faudra pas modifier l’interface ens192 afin qu’elle garde la connectivité vers internet mais nous modifierons que les interfaces des vlans (ens224 et ens256)
</summary>  

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/95287256-2075-4099-926f-7122324c7048)
![image](https://github.com/a-kalin0/Admin-3/assets/114411228/4cb4c321-d5a1-441c-87ab-a3c77a96b3c2)
</details>


<details>
<summary>
7.2 Une fois fait nous pouvons relancer le redémarrez le service avec la commande network service network restart
Nous pouvons maintenant tester la connectivité entre le client et le serveur en faisant un ping.
</summary>  

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/9c445b0c-322a-4787-9e02-fed91a209897)
</details>


<details>
<summary>
7.3 Configurer le fichier httpd.conf comme suite en allant dans cd /etc/httpd/conf, la seule chose à modifier est le nameserver qui doit être l'adresse de votre serveur
</summary>  

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/44d735da-68be-4213-ac33-3ba469716568)
</details>


<details>
<summary>
7.4 Lancer le serveur en tapant la commande systemctl start httpd et vérifier si le serveur est bien lancé en tapant la commande systemctl status httpd
</summary>  

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/c3ff961c-3c53-471e-90cb-2a9bdf22747a)
</details>


<details>
<summary>
7.5 activez ensuite la NAT sur le routeur  en tapant les commandes suivantes:
sudo iptables -t nat -A POSTROUTING -o ens192 -j MASQUERADE
sudo firewall-cmd --zone=public --add-masquerade --permanent 
sudo firewall-cmd --reload
</summary>  

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/79d521bf-4572-448a-ab00-739d469719d0)
</details>


<details>
<summary>
7.6 Autoriser les requêtes HTTP extérieures vers le port 80:
sudo firewall-cmd --add-port=80/tcp --permanent 
sudo firewall-cmd --reload
</summary>  

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/47466953-e7fd-4f10-b933-d75fdf2bbebc)

ATTENTION si vous n’activez pas la NAT, vous ne saurez pas joindre le site depuis le client et vous verrez apparaître l’erreur suivante : 

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/7069418d-950a-4ce4-9ae7-c94c7242b711)
</details>


<details>
<summary>
7.7 Une fois cela fait, vous arriverez (enfin) à atteindre le site web à partir du client en tapant curl + [l’adresse ip de votre site web]
par exemple : 
curl 192.168.20.1
ou alors avec lynx : lynx http://192.168.20.1
</summary>  

![image](https://github.com/a-kalin0/Admin-3/assets/114411228/d2ce7d4a-072e-415f-ad2c-7c31dfb8e39e)
![image](https://github.com/a-kalin0/Admin-3/assets/114411228/6e80f962-9374-48aa-ac15-7d0c2902e2f8)
</details>

## 8. Ressources utilisés

- [Fichier d'installation de VMWare Workstation Player](https://www.vmware.com/fr/products/workstation-player/workstation-player-evaluation.html) 
- [Fichier ISO d’installation de VMWare ESXi](https://customerconnect.vmware.com/fr/downloads/info/slug/datacenter_cloud_infrastructure/vmware_vsphere/7_0 )
- [Fichier ISO d'installation de CentOS7](https://www.centos.org/download/)

## 9. Bibliographie

* source pour le point 2.27 : H. Mills, [« How To Install the Apache Web Server on CentOS 7 »](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7). Consulté le: 9 octobre 2013. [En ligne]. 

* Source pour point 7 : Y. Sandfort, [« CentOS 7 - NAT Router basic configuration »](https://www.comdivision.com/blog/centos-7-nat-router-basic-configuration). Consulté le: 9 octobre 2023. [En ligne]. 

