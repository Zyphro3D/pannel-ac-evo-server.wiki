# Véhicules

La banque de véhicules (`/admin/vehicles`) référence les **94 voitures** disponibles dans ACE EVO, organisées par catégorie.

La liste est synchronisée automatiquement au démarrage du panel depuis `aceserver/cars.json`.

> 📸 **Screenshot** — *Grille de véhicules avec images, PI et catégories*

---

## Affichage

Les véhicules sont présentés en grille avec pour chaque voiture :
- **Image** (auto-détectée ou uploadée manuellement)
- **Nom** de la voiture
- **PI** (Performance Index) — indice de performance
- **Catégorie** — Road / Race / Track

---

## Filtres et recherche

| Filtre | Description |
|--------|-------------|
| **Catégorie** | Road (voitures de route), Race (voitures de course), Track (piste) |
| **Recherche** | Recherche par nom en temps réel |

---

## Catégories

| Catégorie | Description |
|-----------|-------------|
| **Road** | Voitures de route, PI généralement inférieur |
| **Race** | Voitures de course homologuées |
| **Track** | Voitures de piste, PI élevé |

---

## Uploader une image (superadmin)

Si aucune image n'est détectée automatiquement, un superadmin peut en uploader une manuellement :

1. Cliquer sur la carte du véhicule
2. Cliquer **Uploader une image**
3. Sélectionner un fichier (WebP, JPG ou PNG)

L'image est stockée dans le volume `media/` et persiste entre les rebuilds Docker.

---

## Utilisation dans la configuration

Les véhicules de la banque alimentent directement le sélecteur de voitures dans :
- L'[éditeur de configuration serveur](Configuration-serveur#voitures)
- Le formulaire de [création d'événement](Evenements#voitures-autorisées)
