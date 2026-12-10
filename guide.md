# Site LS DESIGN : guide d'utilisation

Ce dossier contient ton site portfolio complet. Il fonctionne sans installation : pas de Node.js, pas de base de données, pas de compte à créer pour l'essayer.

## Pourquoi un site « statique » plutôt que Next.js ?

Le brief proposait React/Next.js. Pour un portfolio, j'ai choisi du HTML, CSS et JavaScript simples parce que :

- tu peux modifier tes projets dans **un seul fichier texte**, sans rien compiler ;
- le site s'ouvre en double-cliquant sur `index.html` ;
- on le met en ligne gratuitement en glissant le dossier sur Netlify (voir plus bas) ;
- il est très rapide à charger, même en 3G/4G, et aucune bibliothèque externe n'est à maintenir.

## Contenu du dossier

```
lsdesign242/
├── index.html            → la page (structure et textes fixes)
├── css/style.css         → le design (couleurs, polices, animations)
├── js/donnees.js         → ⭐ TES DONNÉES : projets, contacts, réseaux
├── js/main.js            → le fonctionnement (filtres, fenêtre projet, formulaire)
├── images/
│   ├── projets/          → images en grand (1600 px)
│   ├── miniatures/       → images réduites pour la grille (720 px)
│   ├── logo-ls-design.png, logo-symbole.png
│   ├── favicon.png, apple-touch-icon.png
│   └── apercu-partage.jpg → image affichée quand on partage le lien
├── robots.txt, sitemap.xml
└── guide.md              → ce guide
```

## 1. Voir le site sur ton ordinateur

Double-clique sur `index.html`. Il s'ouvre dans ton navigateur. Les polices Montserrat et Inter se chargent depuis Google Fonts : il faut une connexion internet pour les voir.

## 2. Ajouter une nouvelle réalisation

1. **Prépare l'image** depuis Photoshop : *Fichier › Exportation › Exporter sous…*, format JPG, qualité 80 %.
   - une version de **1600 px** de large → dans `images/projets/`
   - une version de **720 px** → dans `images/miniatures/` (même nom de fichier)
   - nom de fichier sans espace ni accent, par exemple `boutique-awa-logo.jpg`
2. **Ouvre `js/donnees.js`** avec le Bloc-notes (ou mieux, [VS Code](https://code.visualstudio.com), gratuit).
3. Descends jusqu'à `const PROJETS = [`, copie le **MODÈLE** situé juste au-dessus, colle-le juste après `[`, puis remplis :

```js
  {
    id: "boutique-awa-logo",
    titre: "Logo Boutique Awa",
    categorie: "identite",
    client: "Boutique Awa",
    annee: "2026",
    description: "Logo et cartes de visite pour une boutique de prêt-à-porter.",
    objectifs: "",
    solution: "",
    couverture: P + "boutique-awa-logo.jpg",
    miniature: M + "boutique-awa-logo.jpg",
    images: [P + "boutique-awa-cartes.jpg"],
    publie: true,
    vedette: false
  },
```

4. Enregistre et recharge la page.

**Astuces**
- `P +` signifie « dans images/projets/ », `M +` signifie « dans images/miniatures/ ».
- Tu peux aussi mettre une adresse d'image en ligne : `couverture: "https://…/image.jpg"`.
- Les univers possibles : `perez-dakar`, `perez-france`, `abel`, `identite` (logos & chartes), `pub` (affiches publicitaires), `packaging`.
- Chaque univers a sa bande défilante en haut de page et son chapitre dans la grande vitrine animée : ajouter un projet les met à jour automatiquement.
- Optionnel : une version de 340 px de l'image dans `images/bande/` (même nom) allège les bandes défilantes.
- `publie: false` masque un projet sans le supprimer.
- `vedette: true` : les 3 premiers projets « vedette » apparaissent dans la composition de l'accueil.
- L'ordre de la liste = l'ordre d'affichage. Mets tes meilleurs projets en premier.
- `resultats` : remplis-le seulement si tu as des chiffres réels (ex. « +30 % d'abonnés en 2 mois »).
- Une catégorie sans projet n'apparaît pas dans les filtres.
- Si la page devient vide après une modification, il manque probablement une virgule ou un guillemet : compare avec un projet existant.

## 2 bis. Ajouter une vidéo (univers « Motion design »)

1. Exporte la vidéo en **MP4 vertical 720 × 1280** (H.264), idéalement moins de 8 Mo, et place-la dans `videos/` (nom sans espace ni accent).
2. Exporte une image de couverture (une image fixe de la vidéo) en JPG dans `images/projets/` (1080 px de large), `images/miniatures/` (720 px) et `images/bande/` (340 px), avec le même nom.
3. Dans `js/donnees.js`, copie un projet `motion-…` existant et change `id`, `titre`, `client`, `description`, `couverture`, `miniature` et `video: V + "ma-video.mp4"`.

La vidéo s'affiche en premier dans la fenêtre du projet, avec le lecteur intégré, et la carte porte le badge « ▶ Vidéo ».

## 2 ter. Ajouter une charte graphique

La section « Chartes graphiques » présente chaque charte comme un livret qu'on feuillette en plein écran.

**Le plus simple, depuis GitHub :**
1. Ouvre ton dépôt, va dans le dossier `ajouter/chartes/`.
2. *Add file › Upload files* et dépose le **PDF** de la charte (nom conseillé : `CHARTE_NOM_DE_LA_MARQUE.pdf`).
3. Clique sur *Commit changes*. En une à deux minutes, GitHub découpe chaque page en image et ajoute la charte au site.
4. Ensuite, dans `js/donnees.js` (bloc `const CHARTES`), complète `client`, `secteur`, `annee`, `description` et, si tu veux, les `couleurs` (codes du type `"#FF5A1F"`).

Déposer à nouveau un PDF du même nom remplace les pages de la charte existante. Pour masquer une charte sans la supprimer : `publie: false`.

## 3. Modifier tes coordonnées et réseaux

Tout est en haut de `js/donnees.js`, dans `SITE` : téléphone, numéro WhatsApp, e-mail, adresse du site et pages Facebook, Instagram et TikTok de LS DESIGN. Tant qu'une adresse est vide, le bouton ouvre une recherche « LS DESIGN » sur le réseau : colle l'adresse exacte de ta page pour qu'il y mène directement.

## 4. Le formulaire de contact

- **Par défaut** : quand un visiteur remplit le formulaire, sa demande est mise en forme et un bouton lui permet de l'envoyer sur ton WhatsApp. Rien n'est envoyé sans son action.
- **Pour recevoir les demandes par e-mail** :
  1. crée un compte gratuit sur [formspree.io](https://formspree.io) ;
  2. crée un formulaire, copie son adresse (du type `https://formspree.io/f/abcdwxyz`) ;
  3. colle-la dans `formspree: ""` dans `js/donnees.js`.
  Le message « Votre demande a bien été envoyée » ne s'affiche que si l'envoi a réellement réussi.

## 5. Mettre le site à jour en ligne

Le site est en ligne sur **https://lsdesign242.netlify.app/**. Netlify est relié au dépôt GitHub `loussjaphet242-lgtm/lsdesign242` : chaque modification enregistrée (*commit*) sur la branche `main` met le site à jour automatiquement en une à deux minutes, sans changer le lien.

- **Ajouter des visuels** : dépose-les dans le dossier `ajouter/<id-du-projet>/` sur GitHub (*Add file › Upload files*). Le robot GitHub les redimensionne et les ajoute au projet.
- **Ajouter une charte** : dépose le PDF dans `ajouter/chartes/` (voir 2 ter).
- **Modifier un texte** : ouvre `js/donnees.js` sur GitHub, clique sur le crayon, modifie, puis *Commit changes*.

**Nom de domaine** (ex. `lsdesign.sn` ou `lsdesign.com`) : achète-le chez un registraire, puis dans Netlify, *Domain management › Add a domain*. Pense ensuite à remplacer `lsdesign242.netlify.app` dans `index.html` (balises `canonical`, `og:url`, `og:image`), `robots.txt`, `sitemap.xml` et `siteWeb` dans `js/donnees.js`.

## 6. Encore à compléter

| Où | Quoi |
|---|---|
| `js/donnees.js` → `reseaux` | Adresses exactes des pages Facebook et Instagram LS DESIGN (TikTok est rempli) |
| `js/donnees.js` → `email` | Ton e-mail pro (facultatif) |
| `js/donnees.js` → `formspree` | Facultatif, pour recevoir les demandes par e-mail |
| `js/donnees.js` → `annee` | Certains projets n'ont pas d'année : complète-la si tu la connais |
| `js/donnees.js` → `client` | Vérifie que chaque client accepte d'être cité ; sinon mets `client: ""` |

## 7. Bon à savoir

- Le site respecte le réglage « réduire les animations » des téléphones et ordinateurs.
- Le curseur personnalisé n'apparaît que sur ordinateur.
- Navigation au clavier : Tab pour avancer, Échap pour fermer un projet, flèches gauche/droite pour passer d'un projet à l'autre.
- Le site n'est pas indexé par Google tant qu'il n'est pas en ligne. Une fois publié, tu peux l'ajouter à la [Google Search Console](https://search.google.com/search-console) pour accélérer son référencement.
