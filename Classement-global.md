# Classement global (Leaderboard)

Le classement global (`/results?v=leaderboard`) affiche le **meilleur temps par voiture et par pilote** sur l'ensemble des résultats importés depuis le début de la saison.

> 📸 **Screenshot** — *Page leaderboard avec filtres par circuit et voiture*

---

## Fonctionnement

Le leaderboard est construit à partir de tous les `SessionResult` enregistrés en base. Pour chaque combinaison circuit / voiture / pilote, seul le **meilleur temps absolu** est conservé.

---

## Affichage

Le tableau affiche par ligne :

| Colonne | Description |
|---------|-------------|
| **Rang** | Position dans le classement |
| **Pilote** | Nom in-game + drapeau national |
| **Voiture** | Modèle |
| **Circuit** | Nom + layout |
| **Meilleur tour** | Temps record |
| **Date** | Date de la session où ce temps a été réalisé |

---

## Filtres disponibles

- **Par circuit** — afficher uniquement les temps sur un circuit spécifique
- **Par voiture** — afficher uniquement les temps avec une voiture donnée

---

## Accès

Le leaderboard est accessible publiquement sans connexion. Il reflète uniquement les sessions importées automatiquement — les résultats supprimés n'y apparaissent plus.
