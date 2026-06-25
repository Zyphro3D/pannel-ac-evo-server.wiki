# Paramètres

La page Paramètres (`/settings`) est réservée aux **superadmins**. Elle permet de modifier toutes les variables d'environnement depuis l'interface web, sans accès SSH.

> 📸 **Screenshot** — *Page paramètres avec les différents onglets*

---

## Onglet Panel

Paramètres généraux de l'interface :

| Paramètre | Variable `.env` |
|-----------|----------------|
| URL publique du panel | `PANEL_URL` |
| Fuseau horaire | `PANEL_TIMEZONE` |
| Langue par défaut | `DEFAULT_LOCALE` |
| Port d'écoute | `PANEL_PORT` |
| Cookies sécurisés (HTTPS) | `SESSION_COOKIE_SECURE` |
| URL GitHub (footer) | `PANEL_GITHUB_URL` |

---

## Onglet Serveur

Configuration du serveur ACE EVO :

| Paramètre | Variable `.env` |
|-----------|----------------|
| Nom du serveur | `SERVER_NAME` |
| Nombre max de joueurs | `SERVER_MAX_PLAYERS` |
| Port HTTP ACE EVO | `ACESERVER_HTTP_PORT` |

### Mise à jour ACE EVO

Formulaire pour lancer SteamCMD depuis l'interface :
- **Username Steam**
- **Mot de passe Steam** (masqué)
- **Code Guard** (optionnel, si authentification 2FA)

La progression s'affiche en temps réel. Le serveur ACE EVO doit être arrêté avant de lancer la mise à jour.

---

## Onglet Bot TCP

Configuration du bot TCP in-game :

| Paramètre | Variable `.env` |
|-----------|----------------|
| Steam ID 64-bit | `ACE_BOT_STEAM_ID` |
| Modèle de voiture bot | `ACE_BOT_CAR_MODEL` |
| Élévation admin automatique | `ACE_BOT_IS_ADMIN` |
| Message de bienvenue | `ACE_BOT_MSG_WELCOME` |
| Message Discord | `ACE_BOT_MSG_DISCORD` |
| Message site | `ACE_BOT_MSG_SITE` |

Voir [Bot TCP](Bot-TCP) pour les détails.

---

## Onglet Discord

| Paramètre | Variable `.env` |
|-----------|----------------|
| Webhook principal | `DISCORD_WEBHOOK_URL` |
| Webhook pilotes | `DISCORD_PILOTS_WEBHOOK_URL` |
| Webhook course | `DISCORD_RACE_WEBHOOK_URL` |
| Lien d'invitation Discord | `DISCORD_INVITE_URL` |

**Tester les webhooks** : boutons de test pour envoyer un message de test sur chaque canal Discord.

---

## Onglet Email

| Paramètre | Variable `.env` |
|-----------|----------------|
| Serveur SMTP | `MAIL_SERVER` |
| Port SMTP | `MAIL_PORT` |
| STARTTLS | `MAIL_USE_TLS` |
| Identifiant SMTP | `MAIL_USERNAME` |
| Mot de passe SMTP | `MAIL_PASSWORD` |
| Adresse expéditeur | `MAIL_FROM` |
| Adresse(s) admin | `MAIL_ADMIN` |

**Tester l'email** : envoie un email de test à l'adresse admin pour valider la configuration SMTP.

---

## Onglet SSL

| Paramètre | Variable `.env` |
|-----------|----------------|
| Chemin certificat | `SSL_CERTFILE` |
| Chemin clé privée | `SSL_KEYFILE` |

---

## Onglet Bannière

Upload d'une image de bannière affichée sur la page d'accueil publique.
- Formats acceptés : JPG, PNG, GIF, WebP
- Taille maximum : 5 Mo

---

## Comptes administrateurs

La section **Comptes** (superadmin uniquement) liste tous les comptes AdminAccount.

> 📸 **Screenshot** — *Gestion des comptes admin avec création et modification*

### Créer un compte admin

| Champ | Description |
|-------|-------------|
| **Nom d'utilisateur** | Identifiant de connexion |
| **Nom d'affichage** | Nom visible dans l'interface |
| **Mot de passe** | Min 10 caractères (majuscule, minuscule, chiffre, spécial) |
| **Rôle** | `admin` ou `superadmin` |

### Modifier un compte

Tous les champs sont modifiables. Le mot de passe peut être laissé vide pour ne pas le changer.

### Activer / Désactiver un compte

Un compte désactivé ne peut plus se connecter. Le compte superadmin principal (défini dans `.env`) ne peut pas être désactivé.

### Supprimer un compte

Un compte peut être supprimé à condition qu'il ne soit pas le **dernier superadmin** actif.

---

## Système

Bouton **Redémarrer le panel** — redémarre le container `ace-panel` sans toucher au serveur de jeu. Utile après une modification de config qui nécessite un redémarrage complet.

> ⚠️ Le redémarrage interrompt la connexion web pendant ~15 secondes.
