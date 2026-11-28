# AC EVO Server Panel — Documentation

> 📖 **Documentation complète, à jour (v2.5), en français et en anglais : <https://evopanel.zyphro.fr/docs/>** · **Full, up-to-date documentation (v2.5), in French and English: <https://evopanel.zyphro.fr/en/docs/>**
>
> 🇬🇧 **New here? Start with the [Getting started guide](Getting-Started)**: install, download the game server, configure your first race and let players join, step by step with screenshots.
>
> 🎬 **Video tutorial (8 min):** [English](https://youtu.be/8FkRYu5EXPA) · [français](https://youtu.be/gVG6A2pLf04)
>
> 🇫🇷 **Nouveau ? Suivez le [guide de démarrage](Getting-Started)** (en anglais) : il reflète l'installation actuelle en une commande. Les autres pages de ce wiki datent de juin 2026 et sont en cours de mise à jour ; le [README](https://github.com/Zyphro3D/pannel-ac-evo-server#readme) fait foi.

Bienvenue sur la documentation complète du **AC EVO Server Panel**, une interface web open source pour gérer un ou plusieurs serveurs dédiés **Assetto Corsa EVO**.

---

## Navigation rapide

### 🚀 Démarrer
| Page | Description |
|------|-------------|
| [Getting started](Getting-Started) | Guide pas à pas (en anglais), à jour |
| [Installation](Installation) | ⚠ Ancienne méthode manuelle, voir le guide |
| [Configuration](Configuration) | Toutes les variables `.env` expliquées |
| [Mise à jour](Mise-a-jour) | Mettre à jour le panel sans interruption |
| [Architecture](Architecture) | Comment Docker, volumes et containers s'organisent |

### 👥 Par rôle utilisateur
| Rôle | Pages |
|------|-------|
| 👁️ **Spectateur / Public** | [Accueil publique](Accueil-publique) · [Timing en direct](Timing-en-direct) · [Résultats](Resultats) · [Classement global](Classement-global) |
| 🏎️ **Pilote** | [Espace pilote](Espace-pilote) |
| 🔧 **Admin** | [Serveur](Serveur) · [Configuration serveur](Configuration-serveur) · [Événements](Evenements) · [Pilotes](Pilotes) · [Véhicules](Vehicules) · [Circuits](Circuits) · [Paramètres](Parametres) |
| ⚙️ **Superadmin** | [Multi-serveur](Multi-serveur) · [Comptes admin](Parametres#comptes-administrateurs) |
| 🤖 **Bot TCP** | [Bot TCP in-game](Bot-TCP) |

---

## Rôles en un coup d'œil

| Rôle | Qui ? | Accès |
|------|-------|-------|
| **Public / Spectateur** | Tout visiteur | Page d'accueil, résultats, timing en direct (lecture) |
| **Pilote** | Compte Driver approuvé | + Dashboard pilote, inscriptions aux événements |
| **Admin** | Compte AdminAccount | + Gestion complète du serveur, événements, pilotes |
| **Superadmin** | Compte AdminAccount superadmin | + Gestion multi-serveurs, comptes admin, paramètres système |

Voir [Rôles et accès](Roles-et-acces) pour le détail complet.

---

## Fonctionnalités principales

- **Serveur de jeu** — démarrage, arrêt, restart, watchdog auto-restart, logs en direct
- **Multi-serveurs** — chaque serveur ACE EVO dans son propre container Docker
- **Config JSON** — éditeur complet (circuit, météo, sessions, voitures) avec roulement de configs
- **Événements** — calendrier, inscriptions pilotes, lancement automatique
- **Timing en direct** — classement live via bot TCP, tours invalides signalés en temps réel
- **Résultats** — import automatique, classement détaillé, leaderboard saison
- **Multilingue** — FR / EN / ES / DE / IT

---

## Liens utiles

- [Dépôt GitHub](https://github.com/Zyphro3D/pannel-ac-evo-server)
- [Releases](https://github.com/Zyphro3D/pannel-ac-evo-server/releases)
- [Signaler un bug](https://github.com/Zyphro3D/pannel-ac-evo-server/issues)
- [Soutenir le projet ☕](https://ko-fi.com/zyphro3d)
