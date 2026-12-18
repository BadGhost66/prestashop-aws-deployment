# 1. Présentation du projet

##  Contexte
Imaginons qu'une entreprise souhaite disposer d'une boutique en ligne pour présenter ses produits, gérer son catalogue, recevoir des commandes et administrer les clients. Plutôt que de développer une application de commerce électronique à partir de zéro, le laboratoire utilise PrestaShop, une application open source déjà développée.
La mission porte principalement sur la conception de l'architecture et le deploiement de cette application dans AWS. Le but est de comprendre et pratiquer les services cloud aws et renforcer nos competences en cloud AWS.

## Application étudiée
PrestaShop est une application web de commerce électronique. Elle propose notamment :
- un front-office destiné aux clients ;
- un back-office d'administration ;
- la gestion des produits, variantes, prix, stocks, clients, paniers et commandes ;
- des modules et thèmes pour étendre ou personnaliser la boutique.

Sources officielles :
- Téléchargement : https://www.prestashop-project.org/download/
- Documentation technique : https://devdocs.prestashop-project.org/9/
- Prérequis système : https://devdocs.prestashop-project.org/9/basics/installation/system-requirements/

## Objectif général
Déployer l' application e-commerce PrestaShop déjà développée dans un environement cloud AWS, en mettant en place une infrastructure couvrant le réseau, l'isolation, l'équilibrage de charge, la capacité multi-AZ, la base de données gérée, le stockage partagé, la sécurité, et la surveillance, ensuite valider l'architecture et le fonctionnement de l'application.

##  Objectifs spécifiques
- Définir un VPC, son plan d'adressage et ses tables de routage.
- Séparer les couches publique, applicative et données.
- Déployer les instances dans deux Availability Zones.
- Configurer ALB, Target Group, contrôles de santé et Auto Scaling.
- Configurer l'acces de l'application en HTTPS
- Externaliser la base de données vers RDS.
- Traiter explicitement les fichiers partagés, la configuration, les sessions.
- Limiter les flux avec les Security Groups et les permissions IAM.
- Préparer les tests fonctionnels, réseau, sécurité, haute disponibilité et restauration.
- Documenter les limites et les coûts réels.

## Périmètre

### Inclus
VPC, sous-réseaux, tables de routage, Internet Gateway, Security Groups, EC2, ALB, Auto Scaling Group, RDS, EFS , IAM, Systems Manager, Secrets Manager et CloudWatch.

### Optionnel ou hors périmètre initial
- Route 53 et achat d'un domaine.
- WAF.
- Paiements réels, logistique commerciale et données clients réelles.
- CI/CD et Terraform, prévus dans une étape ultérieure.
- Garantie d'une disponibilité de production ou d'un niveau de service chiffré.
