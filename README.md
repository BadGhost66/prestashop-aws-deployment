# Déploiement de PrestaShop sur AWS

Ce projet documente le déploiement d'une application web de commerce électronique **PrestaShop**,sur une infrastructure AWS, une solution open source de création et de gestion de boutiques en ligne.
Le travail présenté ici porte sur **l'infrastructure, le déploiement, la configuration et l'exploitation** de cette application dans un environnement cloud.

## Objectif general

Déployer une application e-commerce dans un environement cloud AWS.

## Architecture cible 

L'architecture comprend un VPC réparti sur deux zones de disponibilité, deux sous-réseaux publics pour l'ALB, deux sous-réseaux privés applicatifs pour EC2, deux sous-réseaux privés pour le DB Subnet Group RDS, un ALB, un ASG de deux instances PrestaShop, Amazon RDS for MySQL pour la base de donnée et Amazon EFS pour le partage des fichiers de la boutique entre les instances. L'acces a l'application depuis le navigateur est egalement chiffrer en TLS avec des certificats auto-signés.
[Voir l'architecture](/images/architecture.png)

## Documentation

``` text
presta-shop-aws-lab/
├── README.md
├── docs/
│   └──
│       ├── 01-presentation.md
│       ├── 02-architecture.md
│       deploiement
            ├── presentation.md
            ├── 01_infrastructure_reseau.md
│           ├── 02_gestion_securite.md
│           ├── 03_stockage_donnees.md       
│           ├── 04_repartition_scaling.md
│      
│       ├── couts_&_limites.md
        └── images/
```


> [!IMPORTANT]
> **Statut du projet : déploiement AWS non effectué.**
>
> Ce projet a fait l'objet d'un travail approfondi de conception, de préparation technique et de documentation. L'architecture, les configurations, les scripts et les procédures de déploiement ont été préparés. Cependant, le déploiement sur une infrastructure AWS réelle n'a pas pu être exécuté en raison d'un problème d'accès à mon compte AWS.
>
> Pour comprendre le contexte, le travail réalisé et les limites actuelles du projet, consultez le fichier **[À lire — Statut et périmètre du projet](./IMPORTANT_A_LIRE.md)**.
