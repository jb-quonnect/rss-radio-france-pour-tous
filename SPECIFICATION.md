# Spécification Technique : Algorithme de génération de flux RSS Radio France

Ce document détaille l'algorithme utilisé pour récupérer les données via l'API interne de Radio France et générer un flux RSS complet (non tronqué).

## Pré-requis : En-têtes HTTP (Headers)

Toutes les requêtes vers l'API Radio France doivent inclure les en-têtes suivants pour être acceptées :

- `Accept`: `application/x.radiofrance.mobileapi+json`
- `User-Agent`: `AppRF`
- `x-token`: `9ab343ce-cae2-4bdb-90ca-526a3dede870`

## 1. Recherche d'une émission

Pour trouver l'identifiant (`showId`) d'une émission à partir de son nom.

### Requête API

- **Endpoint** : `https://api.radiofrance.fr/v1/stations/search`
- **Méthode** : `GET`
- **Paramètres de requête (Query Params)** :
  - `value`: Le terme de recherche (URL encodé).
  - `include`: `show` (Indique d'inclure les détails de l'émission dans la réponse).

**Exemple d'URL** :
`https://api.radiofrance.fr/v1/stations/search?value=affaires+sensibles&include=show`

### Traitement de la réponse

La réponse est un objet JSON contenant :
- `data`: Liste des résultats de recherche.
- `included`: Objets liés (ici, les émissions).

**Algorithme** :
1. Filtrer `data` pour ne garder que les éléments où `resultItems.model === "show"`.
2. Pour chaque élément filtré :
   - Récupérer l'ID de l'émission via `resultItems.relationships.show[0]`.
   - Rechercher les détails complets de l'émission dans `included.shows[ID]`.
   - Les informations clés sont :
     - `id`: Identifiant unique de l'émission (utilisé pour l'étape suivante).
     - `title`: Titre.
     - `standfirst`: Description courte.
     - `visuals` / `mainImage`: Pour l'image de couverture.

---

## 2. Récupération des épisodes (Pagination)

Pour obtenir la liste **complète** des diffusions (épisodes) d'une émission.

### Requête API

- **Endpoint** : `https://api.radiofrance.fr/v1/shows/{showId}/diffusions`
- **Méthode** : `GET`
- **Paramètres de requête (Query Params)** :
  - `filter[manifestations][exists]`: `true` (Ne récupérer que les diffusions avec un fichier audio associé).
  - `include`: `show,manifestations,series` (Inclure les métadonnées nécessaires).
  - `page[offset]`: Le numéro de page (commence à `0`).

**Exemple d'URL** :
`https://api.radiofrance.fr/v1/shows/{showId}/diffusions?filter[manifestations][exists]=true&include=show&include=manifestations&include=series&page[offset]=0`

### Algorithme de Pagination

L'API retourne les résultats par pages. Pour obtenir tous les épisodes, il faut boucler tant qu'il y a une page suivante.

**Logique** :
1. Initialiser `page = 0`.
2. Initialiser une liste vide `allDiffusions`.
3. **Boucle** :
   - Appeler l'API avec `page[offset] = page`.
   - Ajouter les éléments de `json.data` à la liste `allDiffusions`.
   - Stocker/Merger les objets `json.included.manifestations` (contient les URL des fichiers audio).
   - Vérifier si `json.links.next` existe.
     - Si **oui** : Incrémenter `page` (`page += 1`) et continuer la boucle.
     - Si **non** : Arrêter la boucle.

**Note sur les détails de l'émission** :
Les détails de l'émission (`json.included.shows[{showId}]`) sont généralement présents dans la première réponse.
*Cas particulier* : Si l'émission n'est pas incluse (très rare), faire un appel de secours vers `https://api.radiofrance.fr/v1/shows/{showId}`.

---

## 3. Construction du flux RSS

Une fois toutes les diffusions récupérées, on construit le fichier XML RSS.

### Structure XML

Le flux suit le standard RSS 2.0 avec des extensions iTunes (`xmlns:itunes`).

#### Balise `<channel>` (L'émission)

- `<title>` : `showDetails.title`
- `<link>` : `showDetails.path` (URL publique sur le site de Radio France)
- `<description>` : `showDetails.standfirst`
- `<itunes:image>` : URL de l'image (voir section "Gestion des images").

#### Balises `<item>` (Les épisodes)

Pour chaque diffusion dans `allDiffusions` :

1. **Trouver le fichier audio (Manifestation)** :
   - Utiliser `diffusion.relationships.manifestations` pour obtenir les IDs.
   - Chercher dans les `manifestations` récupérées précédemment.
   - **Critère de sélection** : Choisir la manifestation où `principal === true` ET `mediaType` n'est ni `"youtube"` ni `"dailymotion"`.
   - *Si aucune manifestation audio n'est trouvée, ignorer cet épisode.*

2. **Propriétés de l'item** :
   - `<title>` : `diffusion.title`
   - `<guid>` :
     - Si `createdTime` > 12 Sept 2022 : Utiliser `diffusion.id`.
     - Sinon : Utiliser `manifestation.id` (pour rétrocompatibilité historique).
   - `<link>` : `diffusion.path`
   - `<description>` : `diffusion.standfirst` (ou `diffusion.bodyMarkdown`).
   - `<pubDate>` : `diffusion.createdTime` converti en format date RFC 2822 (attention, le timestamp API est en secondes).
   - `<enclosure>` :
     - `url` : `manifestation.url`
     - `type` : `"audio/mpeg"`
   - `<itunes:duration>` : `manifestation.duration` (convertir les secondes en `HH:MM:SS`).
   - `<itunes:image>` : URL de l'image de l'épisode.

### Gestion des images

L'API fournit des objets visuels complexes.
**Logique de sélection de l'image** :
1. Chercher dans `visuals` les types `"square_banner"` ou `"square_visual"`.
2. Sinon, prendre le premier élément de `visuals`.
3. Sinon, utiliser `fallbackImgId` (souvent `mainImage`).
4. **Construction de l'URL** :
   `https://api.radiofrance.fr/v1/services/embed/image/{visual_uuid}?preset=568x568`

### Nettoyage XML

Il est crucial d'échapper les caractères spéciaux XML (`<`, `>`, `&`, `'`, `"`) dans tous les textes insérés et de supprimer les caractères de contrôle invalides pour garantir la validité du flux.
