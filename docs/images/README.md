# Captures d'écran à ajouter

Les captures doivent montrer des ressources réellement créées ou des tests réellement exécutés. Elles ne doivent pas être fabriquées pour donner l'impression d'un déploiement réussi.

## Architecture et réseau
- `architecture-cible.png` — diagramme logique mis à jour.
- `01-vpc-details.png` — VPC et CIDR.
- `02-subnets.png` — six sous-réseaux et AZ.
- `03-internet-gateway.png` — IGW attachée.
- `04-route-tables-public.png` — routes et associations publiques.
- `05-route-tables-private.png` — routes privées.
- `06-subnet-associations.png` — associations des tables.

## Sécurité
- `07-sg-alb.png`
- `08-sg-app.png`
- `09-sg-rds.png`
- `10-sg-efs.png` — si EFS retenu.
- `11-iam-role.png` — rôle de l'instance et permissions pertinentes, sans information sensible.
- `12-ssm-managed-instance.png` — si SSM configuré.

## RDS et stockage
- `13-rds-configuration.png`
- `14-rds-subnet-group.png`
- `15-rds-public-access-disabled.png`
- `16-rds-backup-settings.png`
- `17-efs-mount-targets.png` — si EFS retenu.
- `18-shared-files-test.png` — preuve de lecture du même fichier depuis deux instances.

## Application et distribution
- `19-prestashop-version.png`
- `20-prestashop-front-office.png`
- `21-prestashop-back-office.png`
- `22-alb-listeners.png`
- `23-target-group-health.png`
- `24-launch-template.png`
- `25-asg-capacity.png`
- `26-asg-activity-history.png`

## Tests
- `27-test-functional.png`
- `28-test-instance-failure.png`
- `29-cloudwatch-metrics.png`
- `30-cloudwatch-alarm.png` — si alarme configurée.
- `31-restore-test.png` — si restauration testée.

## Règles
- Masquer mots de passe, clés, jetons, données personnelles et identifiants sensibles.
- Ne pas capturer un secret dans User Data ou un fichier de configuration.
- Nommer les captures selon leur contenu.
- Ajouter chaque capture dans la documentation correspondante avec une courte légende : ce qu'elle montre et quel test elle prouve.
- Si une étape n'a pas été réalisée, laisser la capture absente et indiquer « à réaliser ».
