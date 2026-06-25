# Circuits (Tracks)

La banque de circuits (`/admin/tracks`) référence les **36 circuits** disponibles dans ACE EVO avec leurs layouts et longueurs.

La liste est synchronisée automatiquement au démarrage depuis `events_practice.json` et `events_race_weekend.json`.

> 📸 **Screenshot** — *Grille de circuits avec images, layout et longueur*

---

## Affichage

Chaque circuit est présenté en carte avec :
- **Image** du circuit (auto-détectée ou uploadée)
- **Nom** du circuit
- **Layout** — variante (National, GP, Short, Full…)
- **Longueur** — en kilomètres

---

## Circuits disponibles

Les 36 circuits couvrent l'ensemble des tracés inclus dans ACE EVO au moment de la synchronisation. Exemples :

- Monza (GP, Junior)
- Spa-Francorchamps
- Nürburgring Nordschleife
- Red Bull Ring (National, GP)
- Silverstone
- Circuit de la Sarthe
- Mugello
- Barcelona (GP, Club)
- Suzuka
- … et bien d'autres

---

## Uploader une image (superadmin)

Si aucune image n'est disponible automatiquement :

1. Cliquer sur la carte du circuit
2. Cliquer **Uploader une image**
3. Sélectionner un fichier (WebP, JPG ou PNG)

L'image est stockée dans le volume `media/` et persiste entre les rebuilds Docker.

---

## Utilisation

Les circuits de la banque alimentent le sélecteur de circuit dans :
- L'[éditeur de configuration serveur](Configuration-serveur#circuit)
- Le formulaire de [création d'événement](Evenements)

Quand un circuit est sélectionné dans la config, sa longueur et son layout sont affichés automatiquement.
