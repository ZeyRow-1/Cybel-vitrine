# Laboratoire de cybersécurité

Une infrastructure montée de zéro sur un serveur physique, sécurisée de bout en bout, avec une IA hébergée localement pour aider à l'analyse des alertes.

> **Ce dépôt est une vitrine.** Il présente l'architecture générale et les choix de conception. Le code, les configurations et les détails techniques restent privés, pour des raisons de sécurité. Voir la [licence](LICENSE).

## Vue d'ensemble

```mermaid
flowchart TB
    NET["Internet"] --> FW["Pare-feu et segmentation"]
    FW --> ADM["Zone d'administration"]
    FW --> SRV["Zone serveurs"]
    FW --> DMZ["Zone exposée"]
    ADM --> SOC["Supervision de sécurité"]
    SRV --> SOC
    DMZ --> SOC
    SOC --> ORC["Orchestration"]
    ORC <--> IA["IA locale"]
    ORC --> HUM["Validation humaine"]
```

*Schéma volontairement simplifié.*

## Ce que couvre le lab

| Domaine | Ce que j'ai mis en place |
| --- | --- |
| Virtualisation | Machines virtuelles et conteneurs sur serveur physique |
| Réseau | Pare-feu, segmentation par zones, accès d'administration par bastion |
| Identités | Annuaire centralisé, gestion des accès |
| Détection | Collecte et corrélation des événements de sécurité |
| Réponse à incident | Actions orchestrées, avec validation humaine |
| Maintien à jour | Correctifs automatisés, avec point de restauration préalable |
| Exploitation | Supervision des services, sauvegardes, notifications par criticité |
| IA | Modèle spécialisé en sécurité, exécuté localement |

## En détail

- [Réponse à incident](docs/reponse-incident.md) : automatiser sans perdre le contrôle
- [IA locale](docs/ia-locale.md) : à quoi elle sert, et ce que j'ai abandonné
- [Gestion des correctifs](docs/correctifs.md) : mettre à jour sans casser

## État du projet

Le lab évolue en continu et sert de support à mes mémoires de formation. Certaines briques sont stables, d'autres encore en construction.

## Contact

Une question sur un choix d'architecture ? Écrivez-moi sur LinkedIn : [lien à ajouter]. Je peux faire une démonstration en direct dans le cadre d'un échange professionnel.
