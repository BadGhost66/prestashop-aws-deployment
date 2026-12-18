# 5. Amazon RDS for MySQL

## Rôle de la base et flux réseau

PrestaShop stocke dans la base relationnelle une grande partie de ses données métier et de configuration : produits, catégories, clients, commandes, prix et paramètres. Les images et autres fichiers sont pas stockés dans EFS séparément.
Les instances EC2 se connectent à RDS via le nom d'endpoint fourni par RDS et le port TCP 3306. Le Security Group de RDS autorise les connexions entrantes depuis `sg-app`. La base ne doit pas être directement accessible depuis Internet.

##  Disponibilité de la base

Une configuration RDS mono-AZ peut être retenue pour un lab à budgetlimité, mais elle laisse la base comme point de défaillance potentiel. RDS Multi-AZ permet de creer automatiquement une réplique de secours (standby) synchrone dans une autre zone de disponibilité offrant ainsi une haute disponibilité et un basculement automatique en cas de panne de la base principale mais cela entraîne généralement un coût supérieur. Dans notre lab, nous utilisons RDS multi-AZ.

##  Paramètres de conception

| Paramètre | Choix prévu |
|---|---|
| Service | Amazon RDS |
| Moteur | MySQL compatible avec la version de PrestaShop choisie |
| Identifiant | `rds-prestashop-lab` |
| DB Subnet Group | Sous-réseaux privés DB dans deux AZ |
| Accès public | Non |
| Port | TCP 3306, sauf choix validé différent |
| Security Group | `sg-rds` |
| Identifiants | Secret stocké hors du dépôt |
| Sauvegardes automatiques | Activées avec rétention définie |
| Multi-AZ | Cible haute disponibilité, à confirmer selon budget |

Les valeurs exactes de classe d'instance, stockage, version moteur et rétention seront inscrites avant création. Elles ne doivent pas être choisies uniquement sur la base d'un tutoriel ancien.

## Stockage partagé avec Amazon EFS

Amazon EFS est utilisé pour mettre en place un stockage partagé entre les deux instances EC2 hébergeant PrestaShop. Il permet notamment de centraliser les images des produits et les fichiers téléversés par les utilisateurs, afin que les deux instances puissent accéder aux mêmes fichiers.

Le système de fichiers EFS sera monté sur chaque instance EC2 via NFS (TCP 2049), à l'aide de points de montage configurés dans les deux zones de disponibilité. Ainsi, lorsqu'un fichier est ajouté depuis une instance, il devient accessible depuis l'autre instance sans duplication locale.

Le Security Group d'EFS autorisera uniquement les connexions provenant des instances applicatives sur le port TCP 2049. Les répertoires à partager et leurs permissions devront être configurés et validés avant la mise en service.

