# Contexte du TP5

Date : 26 décembre 2023.
Vous trouverez le contenu du TP5 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).

# Introduction

Dans le cadre de ce laboratoire, vous allez travailler dans vCenter. Il s’agit de l’outil de gestion centralisée de VMware. Celui-ci permet de gérer plusieurs serveurs esx depuis un seul endroit, de gérer leur licences et de piloter des fonctionnalités avancées comme les Distributed switches, DRS, HA, vSAN, vMotion, …

Vous trouverez quelques informations qui pourront vous être utiles dans le cadre de ce laboratoire sur le [lien](https://moodle.ephec.be/course/view.php?id=15554) de l'énoncé.

# Prérequis
# Documentation  

## Configuration du deuxième hôte
Dans Proxmox, vous devriez trouver un deuxième hote esx. Celui-ci aura l’identifiant 4[GG]2 où GG est votre numéro de groupe. Par exemple si vous êtes le groupe 21 votre esx sera l’esx 4212.


Configurez cet ESX :

### 1. Au travers de la console proxmox

1.1 Changez l’adresse IP de management conformément au fichier disponible sur Moodle

<details>
<summary>1.1.1 </summary>
</details>

1.2 Changez le nom d’hôte de votre esx pour lui donner le nom de la VM (esxGG2 où GG est votre numéro de groupe)

### 2. Connectez vous sur le GUI de votre ESX et effectuez les configurations suivantes

2.1 Créez un vSwitch VMs ayant comme uplink vmnic3

2.2 Créez un vSwitch SAN ayant comme uplink vmnic2

2.3 Créez un vSwitch vMotion ayant comme uplink vmnic1

2.4 Supprimez le Port Group VM Network

2.5 Créez un port group VMs sur le vSwitch VMs en lui attribuant le VLAN ID adhoc

2.6 Créez un port group SAN sur le vSwitch SAN

2.7 Créez un port group vMotion sur le vSwitch vMotion

2.8 Créez un VMKernel dans le port group SAN avec l’IP ad-hoc

2.9 Créez un adaptateur de stockage iSCSI

2.9.1 Activez l’authentification CHAP

2.9.2 Liez le VMKernel attaché au port group SAN

2.9.3 Introduisez l’IP ad-hoc dan le champ ‘dynamic discovery’

### 3. Connectez vous sur la console vCenter1 avec vos identifiants labo

### 4. Créez un cluster dans le Datacenter ‘Labo’ et ajoutez-y vos ESX

### 5. Activez le vMotion sur le vmKernel ‘Management Network’

### 6. Validez que vous pouvez migrer vos VM d’un hôte à l’autre

# Sources