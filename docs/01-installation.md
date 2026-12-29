# Installation

## 1. YouTube Music

1. Installe l'application depuis sa [page officielle](https://github.com/pear-devs/pear-desktop/releases) et connecte ton compte.
2. Ouvre **Extensions > Serveur API** et active-le. Laisse le port **26538**.
3. Redémarre l'application et lance une musique.

## 2. Streamer.bot

1. Télécharge [`GODAS-SONG-REQUEST-V4.sb`](../streamerbot/GODAS-SONG-REQUEST-V4.sb).
2. Dans Streamer.bot, clique sur **Import**, glisse le fichier dans la fenêtre, puis valide. Tu peux aussi ouvrir le fichier avec le Bloc-notes, tout copier et coller le texte dans **Import String**.
3. Menu **Commands** : active les commandes du groupe « YTM Godas ».
4. Menu **Services > Timers** : active « Auto SR Watcher » (5 secondes, répété).

Pendant l'import, Streamer.bot affiche deux messages normaux : l'un prévient que le pack contient du code C#, l'autre que les commandes arrivent désactivées.

Tu as déjà la V3 ? Fais une sauvegarde de Streamer.bot avant d'importer. La V4 remplace les anciennes actions.

## 3. Vérification

Tape `!godasytm` dans ton chat. Si YouTube Music affiche une fenêtre, clique sur **Autoriser**. La page de contrôle s'ouvre : un ♠ veut dire que c'est bon, un ♦ rouge t'explique quoi corriger.

## 4. Points de chaîne (facultatif)

Crée les récompenses **dans Streamer.bot** (Platforms > Twitch > Channel Point Rewards), pas sur le site de Twitch : sinon le bot ne peut pas rendre les points.

| Récompense | Action à relier | Texte du viewer |
|---|---|---|
| Demander une musique | Song Request | obligatoire |
| Musique prioritaire | Prio | obligatoire |
| Passer sa musique tout de suite | Skip Prio | obligatoire |
| Passer la musique en cours | Skip Song | non |

Ne coche pas « Skip reward requests queue ». Pour relier une récompense : ouvre l'action, puis **Triggers > Twitch > Channel Reward > Reward Redemption**.

## 5. Réglages

Ouvre l'action « Youtube SET UP », change les valeurs, puis retape `!godasytm`.

| Réglage | Rôle | Départ |
|---|---|---|
| `dureeMaxMinutes` | durée max d'une musique | 12 |
| `maxParViewer` | demandes en attente par viewer (0 = sans limite) | 3 |
| `ytmPort` | port du Serveur API | 26538 |
| `ytmHost` | adresse de YouTube Music | 127.0.0.1 |
| `dossierOverlay` | dossier où écrire `nowplaying.json` | vide |

## 6. Affichage OBS (facultatif)

**Avec le visuel fourni :** copie `overlay/sr-terminal.html` dans le dossier indiqué par la page de contrôle, puis ajoute-le dans OBS comme **source navigateur**, en fichier local.

**Avec ton propre visuel :**

1. Ouvre l'action « Youtube SET UP ».
2. Dans `dossierOverlay`, colle le dossier de ton visuel, par exemple `D:\Stream\MonOverlay`.
3. Retape `!godasytm`. Le bot écrit maintenant `nowplaying.json` dans ce dossier.

Laisse `dossierOverlay` vide pour revenir au dossier d'origine : `GodasOverlay\SR`, à côté de Streamer.bot.

Le fichier est mis à jour toutes les 5 secondes environ :

| Champ | Contenu |
|---|---|
| `status` | `PLAYING` ou `PAUSED` |
| `title`, `artist`, `fullTitle` | titre, artiste, titre complet |
| `isSongRequest` | `true` si un viewer l'a demandée |
| `requester` | pseudo du viewer, ou « Playlist aléatoire » |
| `thumbnail`, `url`, `videoId` | pochette, lien, identifiant YouTube |
| `elapsed`, `duration` | temps écoulé et durée, en secondes |
| `elapsedText`, `durationText` | les mêmes, au format `1:23` |
| `progress` | avancement, de 0 à 100 |
| `waiting` | nombre de demandes en attente |
| `updated` | heure de la dernière mise à jour |

Exemple à mettre dans ta page HTML, placée dans le même dossier :

```html
<div id="titre"></div>
<script>
async function maj() {
  try {
    const m = await (await fetch("nowplaying.json?t=" + Date.now())).json();
    document.getElementById("titre").textContent = m.artist + " - " + m.title;
  } catch (e) {}
}
maj();
setInterval(maj, 1000);
</script>
```
