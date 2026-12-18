# Coûts
Le cout est à evaluer directement sur AWS Pricing Calculator


# Limites du projet et perspectives d'amelioration 

Ce document recense aussi les limites de notre projet de déploiement PrestaShop et les éléments qui devraient être ajoutés, configurés ouvalidés avant d'envisager une véritable mise en production.La production exige notamment une sécurité renforcée, une disponibilité vérifiée, dessauvegardes restaurables, une supervision opérationnelle, des procédures de maintenance et une application correctement configurée pour une vraie activité commerciale. Le projet est avant tout un laboratoire technique (lab) destiné à démontrer la conception et les capacitées de déploiement d'une application web sur AWS


- Le projet ne dispose pas encore d'un nom de domaine public dédié à la boutique. L'accès repose donc sur l'adresse DNS fournie par l'Application Load Balancer (ALB).
- L'accès actuel a l'application bien qu'elle soit en https utilise un certficat de chiffrement auto-signé, avec un vrai domaine il faudra utiliser une certificat public fournit par ACM.
- La conception budgétaire prévoit une seule NAT Gateway publique dans le subnet public de l'AZ-A, le nat etant unique, cela introduit un point unique de defaillance
- Une procedure de sauvegarde/restauration doit etre mise en place et les Les objectifs RPO (perte de données maximale acceptable) et RTO (durée maximale acceptable avant reprise) doivent être définis selon lesbesoins réels.
- Renforcer la securité avec une protection DDOs et et utilisé un WAF selon les risques et le besoin
- Pour une boutique à audience importante ou internationale, un CDN comme CloudFront peut améliorer les temps de chargement et réduire une partie de la charge sur les instances.
Des tests de charge sont nécessaires pour connaître les limites de l'architecture et éviter que la base de données ou le stockage ne devienne le principal goulot d'étranglement.

Il convient de preciser que ce projet est un lab et que les donnée utilisé sont juste des données fictives a titre de tests, pour utiliser prestashop en production il faut valider certaines exigences de boutique en ligne tels que une identité de la boutique (nom, logo, coordonnées), catalogue réel (produits, descriptions, prix, stocks), devises, langues, taxes et règles fiscales zones de livraison et frais et délais, Paiement en ligne, politiques remboursement ...