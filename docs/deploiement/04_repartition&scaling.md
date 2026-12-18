# 04- Application Load Balancer et Auto Scaling Group

## Application Load Balancer

L'ALB fournit le point d'entrée web de la boutique et répartit les requêtes vers les instances enregistrées dans un Target Group. Il est configuré dans deux sous-réseaux publics appartenant à deux AZ différentes.

Paramètres à fixer :
- Nom : `alb-prestashop-lab`
- Schéma : Internet-facing
- Sous-réseaux : `Public-ALB-A` et `Public-ALB-B`
- Security Group : `sg-alb`
- Listener : HTTPS 443 avec usage de certificat auto-signé.
- Listener HTTP 80 : redirection vers HTTPS si la configuration TLS est prête.

## Target Group

Nom indicatif : `tg-prestashop-web`.

| Paramètre | Valeur prévue |
|---|---|
| Type de cible | Instances |
| Protocole | HTTP, si le serveur web écoute en HTTP dans le réseau privé |
| Port | 80 réellement configuré |
| Health check protocol | HTTP ou HTTPS |
| Health check path | À choisir et tester, par exemple `/` si le code de réponse convient |
| Success codes | À confirmer selon la réponse observée |
L'ALB envoie périodiquement des requêtes de santé aux cibles et distribue normalement le trafic aux cibles considérées saines. 

## Launch Template

Nom indicatif : `lt-prestashop-web`.

Il définit :
- l'AMI de l'application préparée et validée ;
- le type d'instance choisi après estimation des coûts ;
- le Security Group `sg-app` ;
- un rôle IAM adapté ;
- les paramètres de démarrage non sensibles nécessaires ;
- la version de l'image applicative.


## Auto Scaling Group

Nom indicatif : `asg-prestashop-web`.

Capacité initiale proposée pour le laboratoire :
- minimum : 2 instances ;
- capacité souhaitée : 2 instances ;
- maximum : 2 pour un premier test strictement fixe.

Sous-réseaux : `Private-App-A` et `Private-App-B`.
Target Group : `tg-prestashop-web`.
Distribution : capacité souhaitée répartie sur les deux AZ.


