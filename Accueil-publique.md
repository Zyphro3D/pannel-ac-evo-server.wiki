# Page d'accueil publique

La page d'accueil (`/`) est accessible sans connexion. Elle présente en temps réel l'état des serveurs, les événements à venir et les derniers résultats.

> 📸 **Screenshot** — *Vue générale de la page d'accueil avec les trois sections*

---

## Section 1 — Serveurs en direct

Affiche une carte par serveur ACE EVO actif avec :

- **Nom du serveur** et statut (En ligne / Hors ligne)
- **Nombre de joueurs connectés** et maximum
- **Circuit actuel** et durée de session restante (countdown)
- **Sparkline** de connexions sur les dernières heures
- Bouton **Voir le timing** → [Timing en direct](Timing-en-direct)

> 📸 **Screenshot** — *Carte serveur avec joueurs connectés et countdown de session*

Si plusieurs serveurs sont configurés, ils s'affichent en grille (1, 2 ou 3 colonnes selon le nombre).

---

## Section 2 — Événements à venir

Les événements publiés à venir sont présentés en cartes :

- **1 événement** → carte paysage pleine largeur
- **2+ événements** → grille de cartes portrait

Chaque carte affiche :
- Photo du circuit (si disponible)
- Nom de l'événement et type
- Date, heure (fuseau configuré dans `.env`)
- Nombre d'inscrits / places disponibles
- Bandeau **En cours** animé si l'événement est démarré

Le bouton d'action varie selon le rôle :
- **Admin** → page des inscriptions
- **Pilote** → tableau de bord pilote
- **Visiteur** → page de connexion / inscription

> 📸 **Screenshot** — *Grille d'événements avec carte portrait et bandeau "En cours"*

---

## Section 3 — Derniers résultats

Les 4 dernières sessions importées, avec pour chaque résultat :
- Circuit, mode (Practice / Qualifying / Warmup / Race)
- Date
- Podium (top 3 avec médailles)
- Lien vers le [détail du résultat](Resultats)

---

## Informations complémentaires

- Le **lien Discord** s'affiche en haut de page si `DISCORD_INVITE_URL` est défini dans `.env`
- Le **statut serveur** se rafraîchit automatiquement toutes les **5 secondes**
- La langue s'adapte au choix de l'utilisateur (sélecteur dans la navbar)
