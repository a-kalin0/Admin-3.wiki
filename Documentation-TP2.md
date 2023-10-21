# Contexte du TP2

Date : 9 Octobre 2023.
Vous trouverez le contenu du TP2 d'admin en cliquant sur ce [lien](https://moodle.ephec.be/course/view.php?id=15554).

# Documentation  

## 1. Prise en main de l'ESXi1 du groupe

## 2. Installation d'un serveur Windows Server

## 3. Installation des autres VMs

## 4. Questions

**4.1. Qu’est ce qu’une Organisational Unit (OU)? A quoi ça sert?** [1][2]

En informatique, les unités organisationnelles (OU) permettent de catégoriser les objets dans un répertoire et les noms dans une hiérarchie de certificats numériques. Généralement utilisé pour différencier les objets portant le même nom ou pour distribuer l'autorité de création et de gestion d'objets (par exemple, accorder aux ingénieurs locaux des privilèges de création d'utilisateurs au lieu de gestion de tous les comptes à partir d'un seul groupe central). Les unités organisationnelles apparaissent généralement dans les annuaires X.500 et sont utilisées comme système de regroupement pour les conteneurs de certificats.

Dans la plupart des systèmes, les unités organisationnelles apparaissent au sein de groupes organisationnels de niveau supérieur appelés domaines ou certificats. Dans de nombreux systèmes, une unité d'organisation peut également exister au sein d'une autre unité d'organisation. Lorsque les unités d'organisation sont imbriquées et qu'une unité d'organisation en contient une autre, une relation est créée dans laquelle l'unité d'organisation contenant est appelée l'enfant et le conteneur est appelé le parent. 
Par conséquent, les unités d'organisation sont utilisées pour créer une hiérarchie de conteneurs au sein d'un domaine. Seules les unités organisationnelles appartenant au même domaine peuvent entretenir une relation. Les unités organisationnelles portant le même nom dans différents domaines sont indépendantes.

**4.2. Qu’est-ce qu’une GPO? A quoi ça sert?** [3]

La stratégie de groupe (également connue sous le nom de GPO pour Group Policy Object) est un ensemble d'outils intégrés à Windows Server qui permet au service informatique de gérer de manière centralisée les environnements utilisateur et les configurations des machines via l'application de stratégies. 
Chaque stratégie possède ses propres paramètres, définis par l'administrateur système, qui sont ensuite appliqués aux postes de travail, aux serveurs ou aux utilisateurs.

Grâce aux stratégies de groupe, vous pouvez obtenir une configuration cohérente sur différentes machines de votre groupe informatique ainsi qu'au niveau de l'environnement utilisateur. En effet, les stratégies de groupe peuvent être utilisées pour appliquer des paramètres à Windows lui-même ainsi que pour diriger les utilisateurs (pour leurs environnements, sessions), ou les deux.

Les stratégie de groupe permettent de gagner du temps lors des modifications sur un groupe de postes de travail. En effet, la nouvelle configuration peut être spécifiée dans le GPO et elle est appliquée aux postes clients, ce qui est bien plus efficace que de devoir se rendre sur chaque poste individuellement. Ils sont aussi beaucoup plus flexibles, car en cas de besoin, il est très simple de changer la configuration.

**4.3. Dans les User Groups, quelle est la différence entre un Security Group et un 
Distribution group? Quels sont les scopes possible d’un Security Group et à quoi 
correspond chaque scope?** [4][5]

**Groupe de sécurité** :

- Les groupes de sécurité peuvent constituer un moyen efficace d'accorder l'accès aux ressources à un réseau. Vous pouvez par exemple : 

  - **Attribuer des autorisations utilisateur aux groupes de sécurité dans AD DS** : 
Attribuer des autorisations utilisateur à un groupe de sécurité pour identifier ses membres Que peut-on faire au sein d'un domaine ou d'un groupe ? Les autorisations utilisateur sont automatiquement attribuées à certains groupes de sécurité lors de l'installation d'Active Directory pour aider les administrateurs à identifier le rôle administratif d'une personne dans le domaine.

  - **Attribuer des autorisations à des groupes de sécurité pour des ressources** :
Les autorisations n'est pas la même chose que les droits des utilisateurs, car elles sont accordées à des groupes de sécurité pour une ressource partagée. Elles déterminent qui peut accéder à cette ressource et à quel niveau, comme le contrôle total ou la lecture. Certaines autorisations préétablies sur des objets de domaine sont automatiquement attribuées pour accorder différents niveaux d'accès aux groupes de sécurité par défaut, comme les opérateurs de compte ou les administrateurs du domaine.

    Ces groupes de sécurité sont répertoriés dans les listes de contrôle d'accès discrétionnaire (DACL), qui définissent les autorisations sur les ressources et les objets. Lorsque les administrateurs attribuent des autorisations pour des ressources telles que des partages de fichiers ou des imprimantes, ils doivent les attribuer à un groupe de sécurité plutôt qu'à des utilisateurs individuels. Les autorisations sont distribuées en une seule fois au groupe, plutôt que de manière répétée à chaque utilisateur individuel. Chaque compte ajouté à un groupe reçoit des droits attribués à ce groupe dans Active Directory, et l'utilisateur reçoit ainsi les autorisations définies pour ce groupe.

    De plus, un groupe de sécurité peut être utilisé en tant qu'e-mail, cela veut dire que l'envoi d'un e-mail à ce groupe de sécurité envoie le message à tous les membres du groupe.

**Groupes de distribution** : 

Le but principale des groupes de distribution sont l'envoi d'e-mails à des groupes d'utilisateurs via des applications de messagerie comme Exchange Server. 

Par exemple, une entreprise pourrait créer une liste de distribution pour l'ensemble de ses employés, une autre pour les cadres, et même des listes distinctes pour chaque service. Ainsi, lorsque vous souhaitez envoyer un e-mail à l'un de ces groupes, il vous suffit de sélectionner la liste de distribution correspondante, plutôt que d'ajouter chaque destinataire individuellement. 

Cette méthode permet d'économiser du temps et d'améliorer la précision du processus.

## 5. Ressources utilisées

## 6. Bibliographie