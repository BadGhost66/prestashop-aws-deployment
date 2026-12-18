# 02- Sécurité réseau, IAM et secrets

##  Principe général

Appliquer le moindre privilège. Chaque composant ne reçoit que les flux réseau et permissions nécessaires à son rôle. 

##  Groupes de sécurité

| Groupe | Associé à | Règle entrante prévue | Source |
|---|---|---|---|
| `sg-alb` | ALB | TCP 80 et 443 | `0.0.0.0/0` pour l'accès public web |
| `sg-app` | EC2 PrestaShop | TCP 80  | `sg-alb` uniquement |
| `sg-rds` | RDS MySQL | TCP 3306 | `sg-app` uniquement |
| `sg-efs` | EFS, si retenu | TCP 2049 | `sg-app` uniquement |


##  Flux sortants

| Origine | Destination | Port/protocole | Pourquoi |
|---|---|---|---|
| ALB | Instances applicatives (`sg-app`) | TCP 80 et 443 | Transmettre les requêtes |
| EC2 (`sg-app`) | RDS (`sg-rds`) | TCP 3306 | Accès à la base |
| EC2 (`sg-app`) | EFS (`sg-efs`) | TCP 2049 | Accès NFS si EFS retenu |
| EC2 | Endpoints AWS ou sortie contrôlée | HTTPS 443 | SSM, Secrets Manager, CloudWatch et autres besoins |
| EC2 | Sources de mise à jour approuvées | HTTPS 443, si nécessaire | Mise à jour ou récupération de ressources |

## Administration et secrets

Systems Manager Session Manager est la méthode privilégiée pour administrer les instances sans ouvrir SSH publiquement. Stocker le mot de passe RDS dans AWS Secrets Manager.Associer aux instances un rôle IAM via un instance profile.

# Configuration du chiffrement HTTPS 
# Objectif : 
L'objectif est de sécuriser l'accès à l'application Flask hébergée sur AWS en mettant en place HTTPS au niveau de l'Application Load Balancer (ALB). Cette configuration permet de chiffrer les communications entre les utilisateurs et l'infrastructure AWS, sans nécessiter de modification de l'application Flask ni de reconstruction de l'AMI.
## Fonctionnement
Le chiffrement TLS est terminé au niveau de l'Application Load Balancer.
Le navigateur établit une connexion HTTPS sur le port 443. L'ALB utilise un certificat numérique pour sécuriser cette connexion, déchiffre les requêtes reçues puis les transmet aux instances EC2 via HTTP sur le port applicatif 5000.
Les instances Flask traitent les requêtes et renvoient les réponses à l'ALB, qui les transmet ensuite au navigateur via HTTPS.
## Génération du certificat auto-signé
Après la création du Load Balancer et la récupération de son nom DNS public, un certificat auto-signé est généré avec OpenSSL.
Le nom DNS du Load Balancer est renseigné dans le champ SAN (Subject Alternative Name) afin de permettre la vérification de l'identité du serveur.
Deux fichiers sont générés :
- `alb.crt` : certificat numérique.
- `alb.key` : clé privée associée au certificat.
## Importation dans AWS Certificate Manager
Le certificat et sa clé privée sont importés dans AWS Certificate Manager (ACM), dans la même région AWS que le Load Balancer.
ACM permet ensuite de mettre ce certificat à disposition de l'Application Load Balancer.
## Configuration des listeners de l'ALB
Deux listeners sont configurés :
- **HTTP (port 80) :** redirige automatiquement les requêtes vers HTTPS.
- **HTTPS (port 443) :** utilise le certificat importé dans ACM et transmet les requêtes au groupe cible contenant les instances EC2.
## Configuration des Security Groups
Le Security Group de l'ALB autorise les connexions entrantes sur les ports 80 et 443 depuis Internet.
Le Security Group des instances EC2 autorise le trafic applicatif sur le port 5000 uniquement depuis le Security Group de l'ALB.
Cette configuration empêche les utilisateurs d'accéder directement aux instances applicatives depuis Internet.
## Limites de la configuration
Le certificat utilisé est auto-signé. Le navigateur peut donc afficher un avertissement de sécurité, même si la connexion est chiffrée.
La communication entre l'ALB et les instances EC2 reste en HTTP. Le chiffrement est donc assuré entre le navigateur et le Load Balancer, et non de bout en bout.


