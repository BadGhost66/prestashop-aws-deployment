# 01- Conception du réseau AWS

## Région et Availability Zones

Région et az choisie **à compléter au déploiement**.

##  VPC

| Paramètre | Valeur prévue |
|---|---|
| Nom | `vpc-prestashop-lab` |
| IPv4 CIDR | `10.20.0.0/16` |
| DNS resolution | Activée |
| DNS hostnames | Activée  |


## Plan d'adressage

| Sous-réseau | CIDR | Zone logique | Type | Utilisation |
|---|---|---|---|---|
| `Public-ALB-A` | `10.20.1.0/24` | AZ-A | Public | ALB |
| `Public-ALB-B` | `10.20.2.0/24` | AZ-B | Public | ALB |
| `Private-App-A` | `10.20.11.0/24` | AZ-A | Privé | EC2-A |
| `Private-App-B` | `10.20.12.0/24` | AZ-B | Privé | EC2-B |
| `Private-DB-A` | `10.20.21.0/24` | AZ-A | Privé | RDS DB Subnet Group |
| `Private-DB-B` | `10.20.22.0/24` | AZ-B | Privé | RDS DB Subnet Group |


## ## Internet Gateway et tables de routage

### Table publique `rt-public`
Associations : `Public-ALB-A`, `Public-ALB-B`.

| Destination | Cible | Rôle |
|---|---|---|
| `10.20.0.0/16` | `local` | Communication dans le VPC |
| `0.0.0.0/0` | Internet Gateway | Route par défaut vers Internet pour les ressources publiques |

### Table privée applicative
Associations : `Private-App-A`, `Private-App-B`.

| Destination | Cible | Rôle |
|---|---|---|
| `10.20.0.0/16` | `local` | Communication interne |
| Route sortante optionnelle | NAT Gateway ou endpoints appropriés | Accès aux dépendances et API AWS si nécessaire |

### Table privée données
Associations : `Private-DB-A` , `Private-DB-B`

| Destination | Cible | Rôle |
|---|---|---|
| `10.20.0.0/16` | `local` | Communication interne au VPC |

RDS ne doit pas avoir de route Internet directe. La base n'a pas besoin d'une adresse IP publique.

## Choix de sortie des instances privées
**Utilisation d'un NAT Gateway :** permet à des instances privées d'initier des connexions vers Internet. Elle entraîne des frais horaires et de traitement. Pour une conception résiliente, étudier une NAT Gateway par AZ ; une seule NAT Gateway réduit certains coûts mais crée une dépendance à une AZ et peut entraîner du trafic inter-AZ.
