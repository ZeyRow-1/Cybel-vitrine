# Réponse à incident

**Objectif :** réagir vite, sans laisser une automatisation prendre seule une décision sensible.

```mermaid
flowchart LR
    A["Alerte"] --> B["Enrichissement du contexte"]
    B --> C["Analyse par l'IA locale"]
    C --> D{"Validation humaine"}
    D -->|Oui| E["Action"]
    D -->|Non| F["Classement"]
    E --> G["Compte rendu"]
    F --> G
```

## Mes choix

**Un seul point de décision.** Toutes les actions passent par l'orchestrateur. Je sais donc toujours où une décision a été prise, et pourquoi.

**L'humain valide.** Un faux positif suivi d'une action automatique peut faire plus de dégâts que l'incident lui-même.

**Un seul message par incident.** Je reçois le résultat, pas chaque étape. Trop de notifications, et on finit par ne plus les lire.

**Des workflows courts.** Un grand workflow est difficile à relire et à corriger. Je les découpe par fonction.
