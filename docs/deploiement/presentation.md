# Préparation et déploiement de PrestaShop

# Préparation déploiement et configuration de l'application

Pour héberger cette application de manière résiliente et sécurisée, l'infrastructure déployée sur AWS repose sur une architecture multi-couches répartie sur deux zones de disponibilité (Availability Zones). On distingue un Application Load Balancer (ALB), exposé dans les sous-réseaux publics, recevant le trafic entrant des utilisateurs et le distribuant vers la couche applicative. Cette couche est composée d'instances Amazon EC2 hébergeant PrestaShop, réparties sur les deux zones de disponibilité et gérées dynamiquement par un Auto Scaling Group.

Les données de la boutique sont réparties entre deux services : Amazon RDS for MySQL, configuré en Multi-AZ pour stocker les données de l'application (produits, clients, commandes, etc.), et Amazon EFS, utilisé comme stockage partagé pour permettre aux différentes instances EC2 d'accéder aux mêmes fichiers de la boutique, notamment les images et les fichiers téléversés.

Enfin, la sécurité globale et l'observabilité sont assurées par des Security Groups appliquant le principe du moindre privilège, ainsi que par Amazon CloudWatch pour le suivi des ressources.

**## L'architecture réseau du déploiement**

[Aller à la configuration réseau](01_infrastructure_reseau.md)

**## Accès et sécurité du déploiement**

[Aller à la sécurisation](02_gestion_securite.md)

**## Base de données et stockage partagé**

[Aller à la configuration de la base de données et du stockage](03_stockage_donnees.md)

**## ALB & Auto Scaling**

[Aller à la configuration](04_repartition&scaling.md)


## Etapes de deploiement

## 1. Decisions techniques, identifiants de ressources utiles et evaluation des coûts
Dans ces etapes nous avons les choix technique a conserver durant tout le lab tel que la region aws, la version de prestashop, de php, de apache, de MySQL, l'OS a utiliser pour les instances applicatives ... .
Nous avons egalement fixer et noter les noms et identifiants de certaines ressources tel que les noms de groupe de securité, des subnets, des alb, des target groupe, de la base de donnée ... 
enfin nous avons evaluer les coûts de notre architecture avec pricing calculator et fixer note budget. 

## 2. Creation et preparation du builder 
Creer un vpc et un reso public, creer le builder, installer Apache/PHP/PrestaShop et tous les paquets et réussir le test apache et php.

## 3. finaliser le buider et creer l'ami
Dans cette etapes, on a creer les 5autre subnet, les SG et créer RDS, EFS, les secret secrets et ALB, les table de routage et les routes puis les tester. Monter EFS, créer l'utilisateur DB, installer PrestaShop une seule fois, enregistrer sa config dans Secrets Manager, et créer AMI finale. Creer aussi le nat gateway pour les instances privées

## 4. Creer l'asg, configurer le chiffrement HTTPS et lancer nos applications sur nos instances

## 5. effectuer des tests de fonctionnement sur l'application et verifier la validité de l'architecture.
























## 6.1 Confirmer la version et les prérequis

1. Ouvrir le site officiel : https://www.prestashop-project.org/download/
2. Sélectionner une version stable prise en charge.
3. Noter la version exacte, le numéro de correctif et la date de téléchargement.
4. Consulter les exigences correspondantes : https://devdocs.prestashop-project.org/9/basics/installation/system-requirements/
5. Confirmer les versions PHP et MySQL/MariaDB et les extensions PHP requises.
6. Télécharger le paquet stable officiel. Ne pas utiliser le dépôt de développement comme s'il s'agissait d'un paquet de production.
7. Conserver le lien de source et, si disponible, vérifier l'intégrité du paquet.

Version choisie : **à compléter**.
PHP choisi : **à confirmer après lecture de la matrice officielle**.
Moteur SQL/version : **à confirmer**.

La documentation actuelle de PrestaShop 9 indique Apache 2.4+ et une compatibilité Nginx, MySQL 5.7 minimum ou MariaDB 10.2 minimum, mais les versions PHP prises en charge diffèrent entre sous-versions de PrestaShop 9. Il faut confirmer le tableau actuel avant de fixer la pile serveur.

## 6.2 Stratégie de déploiement reproductible

L'ASG doit pouvoir remplacer une instance et lancer une nouvelle instance sans opérations manuelles improvisées. Deux approches sont possibles :

### Approche A — AMI préparée
1. Créer temporairement une instance de construction contrôlée.
2. Installer le système, le serveur web, PHP et ses extensions.
3. Installer les fichiers de la version stable choisie.
4. Préparer le montage du stockage partagé.
5. Valider les services et la configuration.
6. Créer une AMI privée après avoir vérifié qu'elle ne contient pas de secrets en clair.
7. Utiliser cette AMI dans le Launch Template.

**Limite :** une AMI ne doit pas embarquer le mot de passe de la base en clair. La configuration sensible doit être injectée ou récupérée de façon sécurisée au démarrage.

### Approche B — image/artefact et configuration au démarrage
Préparer une image ou un artefact versionné, puis utiliser un mécanisme contrôlé de démarrage pour configurer l'instance. Cela exige de prévoir l'accès aux sources, aux secrets et aux API AWS nécessaires. Ne pas supposer qu'une instance privée peut télécharger depuis Internet sans NAT, endpoints ou autre accès configuré.

Pour ce laboratoire, l'approche exacte sera choisie avant de créer le Launch Template.

## 6.3 Installation initiale et configuration de la base

PrestaShop nécessite une installation initiale qui crée le schéma de base et la configuration de la boutique. Cette opération ne doit pas être exécutée simultanément sur toutes les instances de l'ASG.

Plan logique :
1. Préparer la base RDS et les identifiants applicatifs.
2. Déployer une seule instance de bootstrap ou un environnement temporaire contrôlé.
3. Exécuter l'installation initiale de PrestaShop selon le guide officiel.
4. Vérifier le front-office et le back-office.
5. Configurer les chemins de fichiers partagés et vérifier les permissions.
6. Définir comment la configuration commune est fournie aux instances de remplacement.
7. Seulement après validation, créer l'image ou le mécanisme reproductible utilisé par l'ASG.

Le détail des fichiers de configuration et de leur format doit être vérifié pour la version exacte retenue. Ne pas recopier une procédure de PrestaShop 1.7/8 sans vérification pour PrestaShop 9.

## 6.4 Fichiers partagés : condition préalable au multi-instance

Avant d'ajouter une deuxième instance :
- identifier les répertoires de PrestaShop contenant les images et fichiers téléversés ;
- identifier les répertoires qui doivent être partagés et ceux qui ne doivent pas être montés ;
- choisir EFS ou une autre stratégie explicitement validée ;
- configurer les permissions et le montage ;
- tester la création d'une image depuis une instance puis son affichage depuis l'autre ;
- vérifier que les mises à jour ne sont pas écrites uniquement sur le disque local d'une instance.

EFS est une option à étudier, pas une solution à déclarer fonctionnelle sans test. Les modules peuvent stocker des fichiers à d'autres emplacements.

## 6.5 Configuration de la boutique

Pendant l'installation :
- définir la connexion à RDS ;
- utiliser des identifiants dédiés à l'application ;
- créer un compte administrateur protégé ;
- choisir la langue, le pays et les paramètres de démonstration nécessaires ;
- utiliser uniquement des produits et données fictifs ;
- éviter tout paiement réel.

Après installation, appliquer les recommandations de sécurité officielles, notamment la protection du back-office et la suppression ou neutralisation des éléments d'installation selon les instructions de la version.

## 6.6 Préparation de l'instance pour l'ALB

Le serveur web doit écouter sur le port choisi, généralement TCP 80 pour le trafic interne ALB vers l'instance, sauf si HTTPS est configuré jusqu'à l'instance. Le port du Target Group et la règle entrante de `sg-app` doivent correspondre exactement.

Définir un health check stable. Le chemin `/` peut dépendre de la configuration et rediriger ; choisir un chemin qui retourne un code attendu et ne révèle aucune donnée sensible. Vérifier les codes de réponse avant de configurer le Target Group.

## 6.7 Configuration commune et secrets

La configuration doit permettre à toutes les instances de se connecter au même RDS et au stockage partagé. Le mot de passe ne doit pas être inclus en clair dans :
- le dépôt Git ;
- le User Data ;
- une AMI partagée ;
- les logs ;
- les captures d'écran.

Si un script de démarrage récupère le secret dans Secrets Manager, il doit avoir des permissions minimales et être testé sur une instance temporaire. Il faut vérifier le format attendu par la version PrestaShop choisie, les permissions du fichier de configuration et les risques d'exposition locale.

## 6.8 Captures à ajouter

- `prestashop-release-version.png`
- `ec2-build-instance.png`
- `web-php-versions.png`
- `rds-connection-configured.png` (sans secret)
- `prestashop-front-office.png`
- `prestashop-back-office.png`
- `shared-files-test.png`
- `launch-template-version.png`

Aucune capture ne doit contenir un mot de passe ou une valeur secrète.
