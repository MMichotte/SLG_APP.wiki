# Etudes des marchés

## Prélude
Il existe de nos jours une multitude de solutions afin d'héberger une application web. Toutes les solutions offrent divers avantages et inconvénients, aussi bien d'un point de vue technologique que financier. Afin de ne pas s'encombrer avec une quantité importante de possibilités, j'ai sélectionné 4 options qui me paraissent les plus adéquates :

- Serveur local
- [Heroku](https://www.heroku.com/home)
- [Microsoft Azure](azure.microsoft.com)
- [Amazon Web Services (AWS)](https://aws.amazon.com)
  
Dans le cadre de ce projet, il est important de préciser les points suivant :
- le client n'a **pas d'informaticien** à temps pleins
- le client souhaite **limiter les dépenses** au maximum
- le **traffic** vers l'application sera **faible** car utilisé uniquement par une ou deux personnes et pendant 2-3h par jour maximum
- dans le futur, un web-shop pourrait être intégré à l'application et donc générer un traffic plus important -> **évolutivité** 

## Solutions

### Serveur Local
#### Description 
Le client utilise actuellement un serveur tournant sous Windows 10 pro. Ce serveur fait tourner leur programme de gestion mais sert également d'ordinateur "classique" pour tous les employés. Notons qu'aucun système de backup automatique n'est mis en place.
La base de données inclue dans leur programme de gestion devant être accessible depuis le site de la carrosserie, une règle de port-forwarding est mise en place dans le firewall de leur routeur. 

#### 💰 Prix
L'infrastructure physique déjà existante et l'utilisation de software gratuit et open-source tel qu'Apache, PostgreSql, fail2ban,... rendraient les coûts négligeables. 

**Coût estimé : `0 €`**

#### ✅ Avantages
- Coût négligeable car infrastructure existante
- Maîtrise totale des données
  
#### ❌ Inconvéniants
- Os du serveur inadapté (Windows 10 pro)
- Maintenance plus compliqué à mettre en place
- Scalability (évolutivité) compliquée voir impossible sans investissement conséquent
- Déploiement continue plus complexe à mettre en place
- Accessibilité extérieur require plus de sécurité
- Nécessite la mise en place d'une meilleur gestion des backups
- Pas de redondance 

### Heroku 
#### Description 

#### 💰 Prix
Fonctionne sur base de plans tarifaire prédéfinit mais modulable.

#### ✅ Avantages

#### ❌ Inconvéniants

### Microsoft Azure 
#### Description 

#### 💰 Prix
Fonctionne sur base du principe `Pay-as-you-go`.

#### ✅ Avantages

#### ❌ Inconvéniants

### Amazon Web Services (AWS)
#### Description 

#### 💰 Prix
Fonctionne sur base du principe `Pay-as-you-go`.

#### ✅ Avantages

#### ❌ Inconvéniants

## Choix retenu 
Après discussion avec le client, le solution retenue est ....