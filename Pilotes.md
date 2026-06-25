# Gestion des pilotes

La page `/drivers` liste tous les comptes Driver créés via le formulaire d'inscription public.

> 📸 **Screenshot** — *Liste des pilotes avec filtres par statut*

---

## Statuts des comptes

| Statut | Signification |
|--------|--------------|
| **En attente** | Inscription soumise, pas encore traitée |
| **Approuvé** | Pilote autorisé à se connecter et s'inscrire aux événements |
| **Refusé** | Inscription rejetée, connexion impossible |

---

## Actions disponibles

### Approuver un pilote
Passe le statut à **Approuvé**. Le pilote peut désormais :
- Se connecter au panel
- Accéder au tableau de bord pilote
- S'inscrire aux événements

Si SMTP est configuré, un email de confirmation est envoyé au pilote.

### Refuser un pilote
Passe le statut à **Refusé**. Le pilote ne peut plus se connecter. Un email de refus est envoyé si SMTP est configuré.

Un pilote refusé peut être approuvé ultérieurement si nécessaire.

### Supprimer un pilote
Supprime définitivement le compte Driver et toutes ses inscriptions associées. Action irréversible.

---

## Filtres

Les pilotes peuvent être filtrés par statut (En attente / Approuvé / Refusé) via les onglets en haut de la liste.

Un compteur affiche le nombre de pilotes dans chaque statut, permettant de voir rapidement les demandes en attente.

---

## Informations affichées

Pour chaque pilote :
- **Nom in-game** — tel que saisi à l'inscription
- **Email** — adresse de contact
- **Date d'inscription**
- **Nombre d'événements** auxquels le pilote est inscrit
