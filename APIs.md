## API

### Données disponibles

Données de l'API dispo :
- **Albums** : infos (type, genre, nom, images, label, etc...), pistes
- **Artistes** : infos, albums, top tracks, artistes liés
- **Browse** : catégories (exemple Party), dernières sorties, featured playlists,  recommandations, genres, ....
- **Follow** : suivis pour un user (suivre artiste, playlist) et agir sur ceux-ci
- **Library** : obtenir les objets sauvegardés pour un user chansons, albums et playlists
- **Perso** : top artiste ou chansons pour un user
- **Player** : dernières chansons écoutées, agir sur l'écoute en cours
- **Playlists** : agir sur les playlists de l'user : changer l'image, ajouter / supprimer des chansons, changer l'ordre, créer
- **Recherche** d'un mot clé : (trouver artiste contenant, chanson et autres)
- **Tracks** : infos, analyse audio, features (dance, loudness, tempo, etc.)
- **Profil utilisateur** : images, followers, etc.


### Limitations de l'API

Spotify définit des limites de requêtes (limite précise non spécifiées) dans leur [documentation](https://developer.spotify.com/documentation/web-api/#rate-limiting) c'est pourquoi nous allons garder des informations en cache pendant un certain temps afin de ne pas atteindre cette limite.

## API Beta

À analyser...