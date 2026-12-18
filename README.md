# EFYL AddressBook : une adresse pour chaque maison de Fotouni

> Donner une adresse à chaque maison d'un village camerounais. Ce projet est né du rêve d'un grand-père. Il est en production depuis le 14 décembre 2026.

<p align="center">
  <img src="carte-fotouni.gif" width="420" alt="Le réseau de rues de Fotouni se dessine, puis les 2 126 adresses apparaissent">
</p>

**Voir l'application :** [home.smartefyl.com](https://home.smartefyl.com) · **Pilotage :** Yann ZEUTSOP, chef de projet digital et Product Owner

*English summary at the end.*

---

## En chiffres

| | |
| ---: | --- |
| **2 126** | adresses validées, une par maison |
| **426** | rues tracées |
| **19** | quartiers |
| **65** | lieux repères : chefferies, places, carrefours, écoles, centre de santé |
| **328** | liens personnels préparés pour que les habitants récupèrent leur adresse |
| **424** | tests automatisés (195 sur Home, 229 sur Census) |

## Le problème

À Fotouni, dans l'Ouest du Cameroun, les maisons n'avaient pas d'adresse utilisable. Pour en trouver une, on demandait son chemin.

Le projet donne à chaque maison un code court, une place sur la carte et une fiche que son habitant peut récupérer et partager. Il est pensé pour le terrain : l'application marche même sans réseau.

## Les 5 applications

| Application | À quoi elle sert | Où elle en est |
| --- | --- | --- |
| **AddressBook Home** | Trouver une adresse, s'y faire guider, récupérer sa maison, partager son adresse | En production depuis le 14/12/2026 : appli Android (téléchargement direct) et version web |
| **AddressBook Census** | Recenser sur le terrain : GPS, boussole, photos, enquêtes | Sécurisée ; migration vers Microsoft Azure répétée avec succès ; 2 294 adresses et 748 enquêtes |
| **MarketPlace** | Commerce local, commandes par WhatsApp | Cahier des charges ; 500 commandes par jour visées |
| **EFYL Ride** | Covoiturage et transport | Cahier des charges, planning de finalisation |
| **Core / FinancialSupervisor** | Paiements et comptabilité | Cahier des charges, planning de finalisation |

## Architecture

```mermaid
flowchart LR
    U["Habitants et visiteurs<br/>Android · navigateur"] --> APP["Application<br/>Expo · React Native<br/>fonctionne hors ligne"]
    APP -- HTTPS --> API["API FastAPI<br/>Azure Container Apps"]
    API --> DB[("Base de données<br/>compatible MongoDB")]
    API --> FILES["Fichiers<br/>Azure Blob Storage"]
    API --> SECRETS["Secrets<br/>Azure Key Vault"]
    DEV["GitHub<br/>une branche par tâche"] --> CI["GitHub Actions<br/>tests à chaque changement"]
    CI -- "OIDC, sans mot de passe" --> INFRA["Infrastructure en code<br/>Bicep"]
    INFRA --> API
    CI --> APK["Build Android<br/>EAS"]
```

- Deux environnements séparés : **test** et **production**. La mise en production se fait à la main, après un accord explicite.
- Sauvegardes chaque nuit, gardées 35 jours, et testées par restauration.

## Comment nous avons travaillé

- **Du cahier des charges au MVP** : cadrage, 17 décisions produit tranchées pour Home, puis un planning de 100 tâches avec jalons et chemin critique.
- **Une tâche, une branche, une revue** : chaque changement passe par une demande de fusion et des tests verts. Jamais de modification directe de la branche principale.
- **Sécurité dès le départ** : une dizaine de failles corrigées avant les utilisateurs ; secrets dans un coffre, jamais dans le code ; robot de déploiement aux droits minimaux ; limites anti-abus adaptées aux réseaux mobiles.
- **Données personnelles** : « l'adresse est publique, l'habitant est privé ». Une note de décision sur la loi camerounaise n° 2024/017, validée par un juriste avant la mise en production. Des données fictives pour tous les tests.
- **Migrer sans rien perdre** : la sortie d'un prototype généré par une IA a d'abord été répétée, avec un contenu vérifié identique, collection par collection.
- **L'IA comme outil** : Claude et Emergent ont servi à produire du code, sous pilotage. Chaque livraison est relue et testée, avec des règles strictes : jamais de secret, jamais de vraie donnée.

## Ce que ce projet m'a appris

| Domaine | Ce que j'ai appris |
| --- | --- |
| Produit | Transformer un besoin de terrain en périmètre de MVP, et dire non à ce qui ne sert pas la date de lancement |
| Projet | Piloter plusieurs applications en parallèle et tenir une date malgré des dépendances externes |
| Cloud et coûts | Dimensionner une infrastructure et arbitrer entre coût, risque et délai |
| DevOps | Faire passer une application du code au serveur, automatiquement et sans risque |
| Données | Fiabiliser des données réelles et prouver qu'une copie est identique à l'original |
| Sécurité | Penser comme un attaquant et appliquer le moindre privilège |
| Conformité | Protéger les données personnelles dès la conception |
| UX | Concevoir pour un public peu connecté et peu habitué aux applications |
| IA | Diriger une IA comme une équipe : objectifs clairs, contrôle de chaque livraison |

## Le code source

Le code des applications est privé : il touche des données d'habitants et l'infrastructure d'EFYL. Une démonstration peut être faite sur demande.

---

## English summary

**EFYL AddressBook gives an address to every house in Fotouni, a village in West Cameroon.** It went live on 14 December 2026: 2,126 validated addresses, 426 streets, 19 neighbourhoods, and an Android and web app that works offline.

Yann ZEUTSOP led the project as digital project manager and Product Owner, from the specifications to production. The stack is Expo/React Native, FastAPI and Microsoft Azure (Container Apps, Key Vault, Blob Storage), with infrastructure as code (Bicep) and continuous deployment (GitHub Actions, OIDC). The work also covered security fixes, Cameroon's data protection law (No. 2024/017), and a rehearsed migration with identical content checked collection by collection. AI tools (Claude, Emergent) were used under his direction, with every change reviewed and tested.

The application code is private. A demo is available on request.
