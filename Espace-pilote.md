# Espace pilote

L'espace pilote est accessible aux comptes Driver approuvés par un admin.

---

## Créer un compte pilote

1. Aller sur `/register`
2. Remplir le formulaire :
   - **Nom in-game** (2 à 30 caractères, visible dans le classement)
   - **Email** (pour les notifications)
   - **Mot de passe** (min 10 caractères, doit contenir majuscule, minuscule, chiffre et caractère spécial)
3. Le compte est créé avec le statut **En attente**
4. Un admin doit approuver le compte depuis la [gestion des pilotes](Pilotes) avant que le pilote puisse se connecter

> 📸 **Screenshot** — *Formulaire d'inscription pilote*

---

## Tableau de bord pilote

Une fois connecté et approuvé, le pilote accède à son tableau de bord (`/pilot/dashboard`) :

### Événements disponibles
Liste des événements publiés et ouverts aux inscriptions :
- Nom, circuit, date, type
- Places disponibles (X / max)
- Bouton **S'inscrire** ou statut de l'inscription en cours

### Mes inscriptions
Historique de toutes les inscriptions du pilote :

| Statut | Signification |
|--------|--------------|
| ⏳ En attente | L'inscription est soumise, en attente de validation par un admin |
| ✅ Confirmée | L'admin a approuvé l'inscription |
| ❌ Refusée | L'admin a rejeté la demande |

Le pilote peut **se désinscrire** uniquement si son inscription est encore en statut **En attente**.

> 📸 **Screenshot** — *Dashboard pilote avec événements disponibles et mes inscriptions*

---

## Connexion

Se connecter via `/login` avec :
- Le **nom in-game** ou l'**email** comme identifiant
- Le mot de passe

En cas de mot de passe oublié : lien **Mot de passe oublié** sur la page de login → réinitialisation par email (si SMTP configuré).

> ⚠️ La protection anti-brute-force bloque le compte pendant 15 minutes après 5 tentatives incorrectes.

---

## Changer la langue

Le sélecteur de langue est disponible dans la barre de navigation pour tous les utilisateurs connectés ou non. Les langues disponibles : **FR, EN, DE, ES, IT**.
