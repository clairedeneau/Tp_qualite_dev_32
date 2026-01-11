Devoir rédigé par Tony Beaujouan et Claire Deneau
# Qualité dev

## Exercice 1

### Tâche 1

1. Quels sont les principaux domaines métiers de l'application Order flow ?

Les principaux domaines métiers de l'application Order Flow sont:
- Le traitement des commandes, avec la gestion du cycle de vie des commande clients (passage de commande, suivi, statuts).
- La gestion des paniers d'achat qui permet aux clients d'ajouter, de modifier ou de supprimer des articles dans leur panier avant de passer commande.

2. Comment les services sont-ils conçus pour implémenter les domaines métiers ?

Les services sont implémenter avec l'architecture en oignon (domaine, application, infrastructure), et sont entièrement indépendant, donc si un service crash, les autres services ne seront que peu impactés. Ils sont également event-driven, c'est à dire que les services communiquent avec des événements entre eux.
Les services d'écriture et de lecture sont séparés, on a par exemple `product-registry-domain-service` qui gère l'écriture des produits (création et modification), et `product-registry-read-service` gère la lecture des produits, en utilisant des projections pour optimiser la lecture.

3. Quelles sont les responsabilités des modules ?

- `apps/store-back`: services qui fournit une API pour le front-end de la boutique en ligne.
- `apps/store-front`: application angular qui fournit l'interface client.
- `libs/kernel`: bibliothèque contenant les modèles de domaine partagés, comme les produits et les événements.
- `apps/product-registry-domain-service`: service de commande des produits, qui gère la création et la modification des produits.
- `apps/product-registry-read-service`: service de lecture des produits, qui fournit une API optimisé pour lire les produits.
- `libs/bom-platform`: Centralise les versions des dépendances gradle utilisé dans le projet.
- `libs/cqrs-support`: Utilitaires pour implémenter le pattern CQRS (Command Query Responsibility Segregation).
- `libs/sql`: Gère les schémas de base de données avec Liquibase.

### Tâche 2

1. Quels sont les concepts principaux utilisés dans l'application Order flow ?

Pour le stockage de donnée, les données sont stockées dans une base de donnée relationnelle, avec pour chaque service sa propre base de donnée.
Les transactions elles sont principalement locales à chaque service, puis génèrent un évènement métier pour les autres services. 
Les évènements métiers représente des faits passés et immuables. Un service peut émettre un évènement, et peut en consommer un provenant d'un autre service.
Les erreurs métiers sont prévisibles et sont détectée directement dans le domaine. Les erreurs techniques (erreur bdd, réseau...) sont gérée directement dans chaque métier utilisant un service, les erreurs sont donc localisées et ne s'échappent pas des services concernés.
Les échanges synchrones entre les services se font en REST, tandis que les échanges asynchrones se font en JSON, avec des DTO d'évènement.

2. Comment les concepts principaux sont-ils implémentés dans les différents modules ?

Les espaces de noms sont utiliser dans tout le projet, par exemple, dans les services java, l'espace de nom est "org.ormi.priv.tfa.orderflow" puis ".productregistry" pour l'écriture, et ".productregistry.read" pour la lecture.
Le stockage de donnée se fait via une base de donnée relationnelle accessible par tout les services.

3. Que fait la bibliothèque `libs/cqrs-support` ? Comment est-elle utilisée dans les autres modules (relation entre métier et structure du code) ?

La bibliothèque `cqrs-support` fournit une infrastructure pour appliquer le pattern CQRS (Command Query Responsibility Segregation), en imposant une structure.
Dans chaque module, la bibliothèque est utilisée en implémentant ses interfaces.

4. Que fait la bibliothèque `libs/bom-platform` ?

La bibliothèque `libs/bom-platform` défniti un BOM (Bill Of Materials), ce qui permet de centraliser les version des dépendances, et garanti que le projet entier utilise les même versions de librairies.

5. Comment l'implémentation actuelle du CQRS et du Kernel assure-t-elle la fiabilité des états internes de l'application ?

LeCQRS impose que toute modification d'état passe par une commande, traiter par un seul handler. Cela permet d'éviter de disperser toutes les commandes. Le Kernel lui, centralise les types immuable, et empêche les états incohérents. La séparation claire entre commande et requêtes permet d'empêcher toute modification dans un état précis.

## Exercice 2

Impossible de réaliser les tâches 1-4, en raison de l'impossibilité d'exécuter le projet.

### Tâche 5

1. Quelle est la différence entre les tests unitaires et les tests d'intégration ?

Les tests unitaires vérifie une classe ou une fonction isolée, mais sans dépendance externe. Là où les tests d'intégration vérifient l'intéraction entre plusieurs composants réels, comme la base de donnée.

2. Est-il pertinent de systématiquement couvrir 100% de la base de code par des tests ?

Non, un taux de 100% peut pousser à écrire des tests inutiles ou fragiles. Il vaut mieux une couverture pertinente, centrée sur les cas critiques.

3. Quels avantages apporte une architecture en couches d'oignon dans la couverture des tests ? Expliquer votre réponse en prenant pour exemple ce que vous avez pu observer sur l'écriture des tests de la tâche 3.

L'architecture en couches d'oignon permet de tester simplement chaque couche individuel, puis de tester la liaison entre chaque couche.

4. Expliquer la nomenclature des packages `infra`, `application`, `jpa`, `web`, `client`, `model`.

Le package `model` contient le coeur métier du projet, avec par exemple les entités, les agrégats ou les règles et exceptions métier.
Le package `application` contient les ports et les use cases, c'est-à dire les services applicatifs, les Query Handlers et les interfaces de persistance ou de messaging. Il dépend de `model`.
Infra contient les implémentations techniques des ports définis dans `application`. C'est là que se trouve l'accès à la base de données ou les APIs externes. Il dépend de `application` et des différents frameworks du projet.
`jpa` est une sous-partie de infra dédiée à la persistance avec JPA/Hibernate. C'est une traduction du `model` en entités JPA.
`web` contient l’interface HTTP/REST. On y trouve les controllers REST, les DTO d’entrée/sortie et les mappers DTO. Ce package dépend de `application` et ne s'adresse jamais directement à la base.
Le package `client` regroupe les clients pour appeler d'autres services. On y trouve les clients REST ou messaging, par exemple. Ils implémentent des ports définis dans `application`.

## Exercice 4
### Tâche 1

1. Expliquer le rôle de l'interface `Projector` dans le système de gestion des événements.

L'interface `Projector` appartient à la couche CQRS commune. Elle est utilisée uniquement côté lecture, et rejoue les évènements pour construire des vues de lecture comme `ProductView` ou reconstruire une vue depuis l'historique. Elle garantit que le modèle de lecture dépend directement des évènements.

2. Expliquer le rôle du type `S` dans l'interface `Projector`.

Le type `S` est un type générique qui représente l'état de projection, c'est à dire la vue de lecture que le projector est en train de construire ou de mettre à jour. Concrètement, il pourrait par exemple être `ProductView` ou `OrderView`. Il sert à répondre efficacement aux requêtes.

4. Quel est l'intérêt de passer par une interface `Projector` plutôt que d'utiliser une classe concrète ?

L’interface permet d’avoir un moteur de projection universel, pendant que chaque domaine fournit sa propre façon de projeter ses événements. Une classe concrète laisserait beaucoup moins de flexiblité et de généricité dans le projet.

5. Quel est le rôle de la classe `ProjectionResult` dans l'interface `Projector` ?

Cette classe sert à exprimer le résultat d'une projection, et à dire au moteur "quoi faire ensuite". Elle évite les exceptions et les `null`, et permet de séparer logique de projection et logique d’exécution.

6. Expliquer en quoi l'usage de la Monade est intéressant par rapport à la méthode de gestion d'erreur traditionnelle en Java et détailler les avantages concrets.

L'usage de la monade est intéressant car il permet de gérer les exceptions de manière plus fluide. Ses avantages sont : un typage fort, pas de `null` ou de `try/catch`, les erreurs deviennent des valeurs manipulables, moins de problèmes de contrôle de flux, et enfin une meilleure lisibilité et testabilité.

### Tâche 2

1. Expliquer le rôle de l'interface `OutboxRepository` dans le système de gestion des événements.

Cette interface est une mémoire tampon utilisée avant la diffusion des évènements. Elle permet de garantir une cohérence entre la base et les évènements et de ne jamais perdre un évènement.

2. Expliquer comment l'`Outbox Pattern` permet de garantir la livraison des événements dans un système distribué.

Il la garantit en supprimant l'espace vide entre transaction locale et publication distribuée. La livraison se fait en deux temps : en 1er, l'évènement est stocké avec le statut "non publié", puis le publisher récupère l'évènement pour publier vers le broker et passe son statut à "publié". De cette manière, chaque évènement est stocké au moins une fois et n'est jamais perdu.

3. En analysant le code existant, décrire le fonctionnement de l'`Outbox Pattern` concrètement dans le contexte de l'application. Créez un diagramme pour illustrer le flux des événements. Créez un diagramme de séquence pour montrer le séquencement des interactions entre les différents composants. Précisez les intéractions transactionnelles.

L’`Outbox Pattern` est implémenté en stockant l’événement métier dans la même transaction que l’entité métier via une table outbox. Un publisher lit ensuite l’outbox et publie l’événement sur le broker, puis marque l’événement comme envoyé.
**Séquence transactionnelle :**
Client → CommandHandler → DB (BEGIN / INSERT Order + Outbox / COMMIT) → Publisher (hors transaction) → Message Broker

4. Expliquer comment l'Outbox Pattern peut être utilisé pour gérer les erreurs de livraison des événements dans cette base de code. Référez-vous ici au schéma de données dans les fichiers XML liquibase et aux implémentations concrètes.

L’insertion de l’événement et la mise à jour métier sont faites dans la même transaction, évitant toute perte. Si la publication échoue, l’événement reste avec un statut PENDING ou FAILED, et un composant publisher relit régulièrement la table et réessaie la livraison. Ainsi, les erreurs de livraison sont gérées par retry et persistance, sans incohérence d’état.

### Tâche 3
1. Expliquer le rôle du journal d'événements dans le système de gestion des événements.

Le journal d’événements enregistre de façon persistante tous les événements métier produits par le système.
C'est une source fiable pour la diffusion des événements vers les autres services, qui permet de reprendre l’envoi en cas d’échec ou de redémarrage et qui renforce la fiabilité et la cohérence du système distribué.

2. Pourquoi l'interface `EventLogRepository` ne comporte-t-elle qu'une seule méthode append ? Pourquoi n'y a-t-il pas de méthode pour récupérer les événements ou les supprimer ?

Le journal d'évènements est un fichier en écriture seule, qui ne doit jamais être modifié. Seuls les composants spécialisés comme le publisher ou la projection peuvent le lire. Cela permet de garantir la fiabilité et la cohérence des évènements.

3. En tirant vos conclusions de votre réponse à la question 2 et de l'analyse de l'application (Objets liés à l'event log, schéma de base de données), déterminez les implications de cette conception sur la gestion des événements dans l'application et quelles pourraient être les autres usages du journal d'événements.

Cette conception impose une gestion des événements fiable, immuable et append-only, évitant toute perte ou altération, ce qui fait que les événements deviennent une source de vérité technique pour la diffusion asynchrone. Elle facilite les retries, la reprise après panne et la cohérence inter-services.
Le journal peut aussi servir à l’audit, au debug, ou à la reconstruction d’état.

### Tâche 4
1. Identifier et expliquer les principales limites de l'architecture CQRS dans le contexte de l'application.

CQRS augmente la complexité structurelle avec plus de classes et de boilerplate. Dans le cas d'un métier simple, la séparation commandes / requêtes est vraiment surdimensionnée, et la duplication des modèles lecture/écriture complique la maintenance. Le débogage est plus difficile également à cause des flux indirects et asynchrones.

2. Quelles limites intrinsèques à CQRS sont déjà compensées par la mise en œuvre actuelle de l'application ?

L'implémentation n'utilise pas d'Event Sourcing, et sa cohérence est maintenue par des transactions locales simples. Les erreurs sont des résultats typés, et non pas des exceptions, et le couplage est réduit par l'utilisation d'une bibliothèque CQRS commune. Enfin, la structure reste très uniforme.

3. Quelles autres limites pourraient être introduites par cette mise en œuvre ?

La mise en œuvre peut introduire du boilerplate excessif pour des cas simples, et la rigidité des commandes/handlers peut freiner l’évolution rapide du métier. De plus, l’absence de read models dédiés limite les optimisations de lecture.

4. Que se passerait-il dans le cas d'une projection multiple (un évènement donnant lieu à plusieurs actions conjointes mais de nature différente) ?

Chaque projection consommerait le même événement indépendamment, et les actions seraient exécutées dans des transactions séparées. Une projection peut échouer sans bloquer les autres, ce qui entraîne une cohérence éventuelle entre projections.