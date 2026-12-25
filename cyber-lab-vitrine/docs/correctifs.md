# Gestion des correctifs

**Objectif :** garder les systèmes et les applications à jour, avec un retour arrière possible.

```mermaid
flowchart LR
    A["Mises à jour disponibles"] --> B["Annonce de ce qui sera modifié"]
    B --> C{"Mon accord"}
    C -->|Oui| D["Point de restauration"]
    D --> E["Mise à jour"]
    C -->|Non| F["Report"]
```

## Mes choix

**Savoir avant d'agir.** Je reçois la liste de ce qui va changer, et rien ne démarre sans mon accord.

**Toujours un retour arrière.** Un point de restauration est créé avant l'intervention.

**Le système et les applications.** Mettre à jour seulement le système d'exploitation laisse une partie du risque en place.
