# 2. Architecture AWS cible

## Architecture logique

```mermaid
flowchart TB
    C[Clients Internet] --> ALB[Application Load Balancer<br/>sous-réseaux publics A et B]
    ALB --> EC2A[EC2 PrestaShop A<br/>sous-réseau privé App A]
    ALB --> EC2B[EC2 PrestaShop B<br/>sous-réseau privé App B]
    EC2A --> RDS[(Amazon RDS for MySQL<br/>privé, Multi-AZ envisagé)]
    EC2B --> RDS
    EC2A --> EFS[(Amazon EFS <br/>fichiers partagés)]
    EC2B --> EFS
    EC2A --> CW[CloudWatch / SSM / Secrets Manager]
    EC2B --> CW
```

Le diagramme représente la cible conceptuelle. Les services optionnels et les flux réels seront adaptés aux décisions finales, puis confirmés par les captures et tests.

## Composants et responsabilités

| Composant | Rôle | Justification |
|---|---|---|
| Amazon VPC | Réseau logique privé | Isoler et organiser les ressources |
| Availability Zones | Emplacements indépendants au sein d'une région | Réduire la dépendance à une seule zone |
| Sous-réseaux publics | Héberger les nœuds de l'ALB | Point d'entrée public |
| Internet Gateway | Connectivité Internet pour le réseau public | Permettre l'accès entrant au ALB public |
| Sous-réseaux privés App | Héberger les instances EC2 | Éviter l'accès Internet direct aux serveurs |
| Sous-réseaux privés DB | Sous-réseaux du DB Subnet Group | Garder RDS privé et réparti sur plusieurs AZ |
| ALB | Répartir le trafic HTTP/HTTPS | Point d'entrée stable et contrôles de santé |
| Target Group | Définir les cibles et les health checks | Diriger le trafic vers les instances saines |
| EC2 | Exécuter le serveur web, PHP et PrestaShop | Couche applicative contrôlable |
| Auto Scaling Group | Maintenir la capacité déclarée | Remplacer une instance défaillante selon la politique configurée |
| RDS for MySQL | Gérer la base relationnelle | Séparer les données et déléguer une partie de l'administration |
| EFS (à valider) | Système de fichiers partagé | Éviter que chaque EC2 ait des images et fichiers différents |
| IAM | Autorisations AWS | Appliquer le moindre privilège |
| Systems Manager | Administration sans SSH public si prérequis satisfaits | Réduire l'exposition de l'administration |
| Secrets Manager | Stocker les identifiants de base | Éviter les secrets dans Git et les scripts |
| CloudWatch | Métriques, journaux et alarmes | Surveillance et diagnostic |
| AWS Certificate Manager | Fournit des certificats SSL/TLS afin de chiffrer le trafic réseau. | chiffrer le traffic avec des certificat auto-signé importés. |


##  Parcours d'une requête

1. Le client saisit l'adresse de la boutique.
2. Si Route 53 est configuré, le nom de domaine résout vers l'ALB.
3. Le client établit une connexion HTTPS avec l'ALB.
4. L'ALB transmet la requête à une cible déclarée saine.
5. Le serveur web et PHP exécutent PrestaShop.
6. PrestaShop lit ou écrit les données dans RDS et accède aux fichiers nécessaires.
7. Les métriques et journaux configurés alimentent les outils d'observabilité.


