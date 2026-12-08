# Textures Rares & Musique Libre — Site hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « Texture_Rare_4000X400_Et_Mini_C »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Texture_Rare_4000X400_Et_Mini_C/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 20 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web **statique**, **100 % hors-ligne** (HTML/CSS/JS pur, sans framework), navigable par double-clic depuis le disque (`file://`). Theme **punk** (noir, rose fluo, rouge, blanc). Langue : francais. Encodage : UTF-8.

## Ouverture locale

Double-cliquez sur **`index.html`** a la racine. Aucune connexion requise.

## Structure du site

```
/index.html                      <- accueil racine (grille des collections)
/image/<collection>/index.html   <- une galerie par collection de textures
/image/<collection>/page-N.html  <- pagination (>50 images)
/musique/index.html              <- lecteur musique (aussi ouvert en pop-up)
/README.md                       <- ce fichier
```

Chaque collection contient les images pleine resolution et un sous-dossier `1/` de miniatures (`mini*`). Le site affiche les **miniatures** dans les grilles (chargement rapide hors-ligne) et ouvre l'**image pleine resolution** dans la visionneuse.

### Collections

| Collection | Medias | Pages HTML |
|---|---:|---:|
| Old Iron Vol3 | 16 | 1 |
| Wooden Board | 17 | 1 |
| Fonds Animer | 18 | 1 |
| Fonds Tissu | 19 | 1 |
| Gold Pattern Sondark | 20 | 1 |
| Paint Splatter And Brushes | 20 | 1 |
| Sky Vol3 | 20 | 1 |
| Tree Bark | 20 | 1 |
| Vivid Bright Watercolor | 20 | 1 |
| Weathered Sea Concrete | 20 | 1 |
| Abstract Watercolor | 23 | 1 |
| JD Beautiful World | 26 | 1 |
| Foiland Glitter Bundle | 27 | 1 |
| Palm Bark | 29 | 1 |
| Acrylic Fluid | 30 | 1 |
| Black | 30 | 1 |
| Graffity | 30 | 1 |
| Paper | 30 | 1 |
| VintagePaper | 60 | 2 |
| Dpi | 21 | 1 |
| Lecteur Musique | 7 | 1 |
| **TOTAL** | **503** | **22** (+1 racine = 23) |

## Fonctionnalites

- **Trois menus** centres sur chaque page : menu principal (11 liens vers le site Pascal Delfosse), menu social (5 reseaux), barre d'outils.
- **Barre d'outils** : bouton *Musique* (ouvre le lecteur en fenetre flottante 480x380, audio persistant), *Police* (cycle 5 polices, memorise), *Accueil* (retour racine), *Mode clair/sombre* (memorise).
- **Visionneuse plein ecran** (lightbox) : clic sur une vignette ouvre l'image pleine resolution, fleches gauche/droite pour naviguer, Echap pour fermer.
- **Miniatures** : les grilles utilisent les miniatures fournies (`1/mini*`) pour un affichage rapide ; les textures pleine resolution ne sont chargees qu'a l'ouverture.
- **Pagination** automatique au-dela de 50 images (Precedent / numeros / Suivant).
- **Persistance** via `localStorage` (theme + police), protegee par `try/catch` pour les navigateurs qui bloquent `localStorage` en `file://`.
- **Mise en page variee** : chaque page possede sa propre forme de tuile, son degrade d'en-tete et son motif de fond (deterministe par nom de collection).

## Ressources externes (echec silencieux)

Chaque page reference des ressources distantes (`filedn.eu`) en **bonus** : `style.css`, `basedusite.css`, `script.js` (icones sociales), favicon, lien canonique. Toutes portent `onerror="this.remove()"` ou sont non bloquantes : **hors-ligne, elles echouent sans casser la page**. Tout le CSS/JS necessaire au fonctionnement est **inline**.

> Le script distant `menu.js` est **volontairement exclu** : il execute `header.innerHTML = menuContent + header.innerHTML`, ce qui recreerait (donc casserait) les boutons de la barre d'outils. Le menu principal est reproduit en HTML inline. Par securite, toute la logique JS utilise la **delegation d'evenements** sur `document` : meme si un script externe reecrit le DOM, les interactions survivent.

## Menu principal — table de mapping (tracabilite)

URL verifiees lors du pre-flight (source : `index_links.js` du site distant ; test de resolution HTTP). Derniere verification : **2026-06-01**.

| Label | URL retenue | HTTP | Source |
|---|---|---|---|
| Accueil | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html | 200 | racine (index_links.js: 'Accueil original' => index.html) |
| Menu Rapide | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html | 200 | fallback racine documente (aucun equivalent reel dans index_links.js) |
| Aleatoire | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/sitealeatoire/index.html | 200 | match index_links.js (sitealeatoire) |
| Mes Bannieres | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html | 200 | match index_links.js (hub prefere aux collections isolees) |
| Musique Pascal | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/La_Musique_Libre/index.html | 200 | match index_links.js |
| Menu Sociaux | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html | 200 | match index_links.js |
| Mon Arts | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Toiles_De_Pascal/index.html | 200 | match index_links.js |
| Video en ligne | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html | 200 | match index_links.js |
| Clips Video | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html | 200 | match index_links.js |
| Folie De Pascal | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html | 200 | match index_links.js |
| Illution Optique | https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/300_illusions_Optiques/index.html | 200 | match index_links.js |

## Recapitulatif chiffre

- **Medias indexes** : 503 (496 images + 7 pistes musique)
- **Pages HTML produites** : 23
- **Collections** : 21
