# Progress

## Jalons

| # | Jalon | État |
| --- | --- | --- |
| 1 | Fondations et conventions | ✅ Terminé |
| 2 | Coquille du site et accueil | ✅ Terminé |
| 3 | Pages projets : Bakery Bliss Café + Sosse | ✅ Terminé |
| 4 | Pages projets : Casa Urpi + L'îlot Câlins + flat design | ✅ Terminé |
| 5 | Page « HTML & CSS » + Tailwind (compétences web) | ✅ Terminé |
| 6 | Page « Compétences » (logiciels + exemples interactifs) | ✅ Terminé |
| 7 | Finitions | ✅ Terminé |
| 8 | Page « Parcours » (savoir-faire & savoir-être) | ✅ Terminé |
| 9 | Accueil : synthèses Parcours & Compétences, cartes-affiches | ✅ Terminé |
| 10 | Refonte des demandes client (accueil, projets, démo, compétences, parcours, contact) | ✅ Terminé |
| 11 | Version NL, sélecteur de langue et transparence IA | ✅ Terminé |
| 12 | Transparence IA rééquilibrée vers le 100 % humain | ✅ Terminé |

## Journal

### 2026-10-19 — Jalon 1

- Création du dépôt public `super-portfolio`.
- Documentation de structure : `README.md`, `.clinerules`, `memory-bank/`.
- Identité posée : jaune/noir/blanc, carrés et rectangles exclusivement.
- Page placeholder publiée, GitHub Pages activé et vérifié : `index.html` et
  `assets/css/style.css` répondent en HTTP 200, build GitHub Pages `built`.
- Décision : gros fichiers en liens externes ; flat design en page dédiée ;
  nom du dépôt `super-portfolio`.

### 2026-10-19 — Jalon 2

- Coquille complète : barre latérale repliable, menu bas responsive (≤ 959 px),
  footer en trois groupes, navigation précédent/suivant, lien d'évitement.
- `assets/css/style.css` réécrit : identité, composants, responsive et thème clair.
- `assets/css/print.css` ajouté.
- `assets/js/nav.js` (retour en haut, thème, copie d'e-mail, état de la barre),
  `assets/js/home.js` (parallaxe et apparitions), `assets/js/viewer.js` (lightbox).
- Accueil mémorable : hero animé, bandeau défilant, manifeste, projets, galerie
  réelle de L'îlot Câlins, outils, méthode, appel à l'action.
- Onze pages complémentaires : portfolio, démo HTML/CSS, à propos, contact,
  mentions légales, 404 et cinq fiches projets (structures à enrichir).
- Cinq visuels de L'îlot Câlins copiés dans `assets/img/lilot/`.
- Vérifications : JS valide, CSS équilibré, liens locaux OK, rendu desktop,
  mobile et thème clair contrôlé par captures Chrome, `scrollWidth` corrigé.
- Site en ligne : pages, CSS, JS et images en HTTP 200 ; accents vérifiés.
- Commit `0846ac0`.

### 2026-10-19 — Jalon 3

- Lecture des PDF avec PyMuPDF (texte et métadonnées) : étude 33 p., charte
  15 p., site 2 p., vidéo 3 p., dataviz 2 p., affiche 1 p., dépliant 2 p.,
  business plan Sosse 10 p.
- 15 aperçus WebP générés (largeur 1000 px, qualité 82) dans
  `assets/img/bakery/` et `assets/img/sosse/`.
- 7 PDF légers copiés dans `assets/fichiers/bakery/` et
  `assets/fichiers/sosse/`.
- 3 gros fichiers (`.fig` 125 Mo, `.mp4` 18 Mo, dataviz 30 Mo) publiés dans
  la release GitHub `livrables-volumineux` ; liens de téléchargement intégrés.
- Page Bakery : hero, « Le projet », grille des 9 livrables, extraits de la
  charte, navigation précédent/suivant.
- Page Sosse : hero, « Le projet », chiffres clés, document et galerie de
  pages, navigation précédent/suivant.
- CSS : `.carte-livrable`, `.badge`, `.doc-actions`, `.doc-vedette`,
  `.galerie-doc`, `.note`, `.visionneuse-telecharger`.
- `viewer.js` : lien de téléchargement de secours pour les PDF.
- Validation : balises OK, 42 + 26 références locales OK, images avec `alt`
  et dimensions, HTTP 200 (HTML, CSS, JS, PDF `application/pdf`, WebP).
- Décisions : WebP ; étude 13,2 Mo conservée ; gros fichiers en release
  GitHub ; Sosse affiché « Adobe Illustrator » car le PDF est signé
  Illustrator 28.4, malgré la mention InDesign du plan.
- Ajouts de périmètre : `html-css.html` recentrée sur les compétences web
  (WordPress, Elementor, Divi, VS Code, Cline) ; nouvelle page
  `competences.html` prévue au Jalon 6.
- Commit `2f49ebd`.
- Déploiement GitHub Pages différé : incident GitHub du 2026-10-19
  (Actions / Pages / Webhooks `degraded`), build `waiting` puis `errored`.
  Code poussé (`e6b31d6`) ; relancer le build après rétablissement et vérifier
  les pages et les assets en ligne.

### 2026-10-19 — Jalon 4

- Retrait du site Bakery : carte « Site web » supprimée (9 → 8 livrables),
  stats `08`, titre « Les 8 livrables », renumérotation 01-08, suppression de
  `assets/fichiers/bakery/site-web.pdf` et `assets/img/bakery/site-web.webp`.
- Casa Urpi : charte graphique 15 p. (InDesign 2025) ; PDF copié et 6 aperçus
  WebP (couverture, logo, couleurs, motifs, déclinaisons, typographie).
- L'îlot Câlins : charte 10 p. (avril 2024) ; PDF copié, 4 aperçus WebP
  (couverture, logo, couleurs, mascottes) et 4 nouveaux visuels
  (carte-monde, hero-site-web, tête blanche, câlin blanc).
- Flat design : 2 SVG copiés + rasters WebP (Playwright/Chrome), 7 visuels
  likeandsee et 4 dessins main levée/tablette convertis en WebP.
- Pages complètes : Casa Urpi, L'îlot Câlins, Flat design, avec galeries,
  lightbox, `nav-fin` et textes issus des PDF.
- CSS : `.apercu--mascotte` et `.galerie-dessins`.
- Validation : 416 références locales OK, balises équilibrées, HTTP 200 avec
  types MIME corrects (PDF, WebP, SVG), Playwright 390/1440 sans débordement,
  lightbox image + PDF (ouverture/Échap), aucune image cassée.
- Captures desktop/mobile dans `docs/captures/` (non publiées).
- Décisions : likeandsee = ancienne micro-entreprise ; L'îlot 2024 ; SVG direct
  + WebP ; visuels « triste » écartés.
- Commit `f60194f`.

### 2026-10-19 — Jalon 5

- Page `html-css.html` réécrite : hero, « Le principe », « Les briques »
  (5 démonstrations), « Environnement & outils », `nav-fin`.
- Démonstrations : HTML sémantique (formulaire), CSS moderne (carte produit),
  JavaScript vanilla (accordéon), Tailwind (comparaison CSS maison/Tailwind),
  Git (timeline des commits).
- `assets/js/demo.js` : onglets ARIA (flèches, Home/End) et accordéon,
  amélioration progressive (sans JS, tous les contenus restent visibles).
- CSS : `.galerie-demo`, `.carte-demo`, `.demo-onglets`, `.demo-code`,
  `.demo-*`, `.timeline`, `.outil`.
- Tailwind Play CDN scopé : `prefix: 'tw-'`, `preflight: false`, couleurs
  `jaune`/`noir` ; vérifié en navigateur (`rgb(255, 213, 0)`).
- Carte portfolio « Démo » et README mis à jour.
- Validation : 418 références locales OK, balises équilibrées, `node --check`
  OK, Playwright 390/1440 sans débordement, onglets/accordéon au clavier,
  aucune image cassée. Seul 404 : `/favicon.ico` (favicon absent, Jalon 7).
- Commit `e4304da`.

### 2026-10-20 — Démo enrichie (pré-Jalon 6)

- Retrait de la démo Git et de sa timeline (`timeline` supprimé du CSS).
- Nouvelles cartes : formulaire de don (ponctuel/mensuel, 5/10/20/50/100 €
  + montant libre), menu responsive dans une fenêtre redimensionnable
  (container query au point de rupture), six exemples CSS, grille 4×3
  redimensionnable (reflow 4 → 3 → 2 → 1 colonnes).
- Logos monochromes des outils (WordPress, Elementor, Divi, VS Code, Cline,
  Git, GitHub) sur tuiles jaunes ; Divi converti en noir/transparent.
- JS : activation du champ « autre », récap du don, pilotage des largeurs
  (fenêtre + grille), compteur de colonnes.
- Textes : intro « Huit démonstrations », carte portfolio « 8 démonstrations »,
  README, `productContext.md` et `activeContext.md` mis à jour.
- Validation : 22 assertions Puppeteer OK (don, menu, grille), captures
  desktop/mobile, `node --check` OK, balises et accolades équilibrées,
  aucune erreur console.

### 2026-10-20 — Photographie (pré-Jalon 6)

- Nouvelle page projet `photographie.html` : 62 photos (20 portraits
  retouchés Lightroom + Photoshop ; 42 rue/voyage dont 9 retouchées
  Lightroom).
- Conversion des JPG en WebP (1000 px, qualité 82, orientation EXIF
  corrigée) dans `assets/img/photo/portraits/` et `assets/img/photo/voyage/`.
- Galerie UI/UX : filtres accessibles (Tout / Portraits / Voyage / Lightroom /
  Photoshop), compteur, grille responsive 4 → 3 → 2 → 1, badges de retouche,
  lightbox (`viewer.js`).
- `assets/js/photos.js` : filtres et compteur, amélioration progressive
  (sans JS, toutes les photos restent visibles).
- CSS : `.galerie-barre`, `.galerie-filtre`, `.galerie-compteur`,
  `.galerie-photo`, `.photo-badge`, `.couverture--photo`.
- Intégration : footer « Projets » (toutes les pages), carte 07 dans
  `portfolio.html`, compteurs de l'accueil (6 projets / 7 cartes),
  `nav-fin` flat-design → photographie → html-css.
- Validation : `node --check` OK, 62 boutons, 0 placeholder, accents UTF-8.
- Commit `85e9b1e`.

### 2026-10-20 — Jalon 6

- Page `competences.html` : hero, méthode (06 logiciels / 06 projets /
  68 pages InDesign / 62 photos), six cartes logiciels avec accordéons
  « Repères techniques », matrice projets × outils (6 lignes + totaux),
  13 preuves filtrables et passerelle vers la page Démo.
- `assets/js/competences.js` : filtres `data-filtre-preuve` (compteur
  `aria-live`, `aria-pressed`), accordéons `data-accordeon`
  (`aria-expanded`) ; sans JavaScript, tout reste visible.
- CSS (+353 lignes) : `.competences`, `.carte-competence`, `.matrice`,
  `.preuves`, `.preuve`, `.preuve-badge`, `.couverture--competences`,
  `.visuellement-cache` ; `.demo-accordeon*` renommé `.accordeon*`
  (`html-css.html` mis à jour ; `demo.js` inchangé car il cible l'attribut).
- Intégration : lien « Compétences » dans la nav et le footer des 14 pages,
  carte 08 du portfolio, compteurs de l'accueil, `nav-fin`
  html-css → compétences → à propos, README (14 pages).
- Sosse : « Illustrator » appliqué dans l'accueil, le portfolio, la fiche
  projet et le README (confirmation encore attendue).
- Correction responsive trouvée à la validation : `.galerie-apercu` et
  `.galerie-dessins` passent à `minmax(0, 1fr)` sous 820/640 px ; les SVG
  de 1920 px et les dessins de 963 px débordaient à 390 px sur
  `flat-design.html`.
- Validation : `node --check` OK sur les 6 JS ; 14 pages × 390/1440 px sans
  débordement ; 0 image cassée ; 0 `id` double ; `aria-current` correct ;
  filtre Photoshop = 2 preuves et compteur « 2 preuves affichées » ;
  accordéon de la page Démo OK ; console vide ; 21 références `assets/`
  de la page Compétences existent.
- Commit `1ebb95c`.

### 2026-10-20 — Jalon 7

- Favicon complet : `favicon.svg` (monogramme VC en rectangles, trois couleurs),
  `favicon.ico` (32×32) et `assets/img/apple-touch-icon.png` (180×180) ;
  liens + `theme-color` dans les 14 pages. Le 404 `/favicon.ico` est résolu.
- Image de partage `assets/img/og-image.png` (1200×630) et métadonnées
  `og:image`, `og:image:width/height/alt`, `twitter:card` sur toutes les pages.
- `robots.txt` et `sitemap.xml` (13 URLs, 404 exclue) ; XML valide et toutes
  les pages du sitemap existent.
- Nettoyage : 10 styles inline remplacés par `.marge-haut`, `.marge-haut-1`,
  `.marge-haut-2`, `.marge-haut-075`, `.actions-ligne`, `.cadre-image--blanc`
  et `.texte-legal` ; `loading="lazy"` ajouté à l'image 404 ; description 404
  allongée. Les variables `--largeur-*` de `html-css.html` restent inline.
- Robustesse : `.competences` et `.preuves` passent aussi à `minmax(0, 1fr)`
  sous 640 px.
- Validation : audit statique 14/14 (lang, h1, description, alt, width/height,
  loading, ids, noopener, pas de lorem), HTTP réel 14/14 (aucun 404, console
  vide, pas de débordement 390/1440, 2 icônes par page), contrastes WCAG AA OK
  sur index, compétences, à propos, contact et portfolio.
- Commit `e6715e8`.

### 2026-10-20 — Jalon 8

- Page `parcours.html` : hero, profil (06 ans d'école d'art, 13 étapes,
  04 métiers), six savoir-faire, frise de treize étapes (emplois, formations,
  activité complémentaire, mobilité), six savoir-être, quatre métiers visés
  et appel à l'action.
- Contenu issu des pages `mes-realisations/parcours.html` (référence
  principale, mise à jour du 10 octobre 2026) et
  `mes-realisations-batiments/parcours.html` (compléments), sans invention.
- CSS : `.frise` (ligne verticale, marqueurs carrés, étiquettes de type,
  tags de compétences) et `.methode--metiers` (4 → 2 → 1 colonnes) ;
  `.frise-entree` en `break-inside: avoid` à l'impression.
- Intégration : « Parcours » dans la nav et le footer des 15 pages,
  `nav-fin` compétences → parcours → à propos, lien depuis `a-propos.html`,
  sitemap (14 URLs), README.
- Validation : balises équilibrées, liens locaux, `aria-current`, responsive
  390/1440, contrastes, 0 placeholder.
- Commit `b99b9ee`.

### 2026-10-20 — Jalon 9

- Accueil : suppression des couvertures abstraites de la section Projets ;
  les cartes deviennent des **affiches typographiques** (grand numéro carré,
  titre massif, métadonnées, bouton « Voir le projet → »).
- `portfolio.html` : même traitement pour les huit cartes, en conservant les
  portées `large/moyenne/etroite/large2`.
- `style.css` : `.carte-projet` (fond alterné, filet jaune supérieur),
  `.carte-titre` agrandi, `.carte-index` carré jaune, `.carte-bouton`,
  carte vedette jaune inversée ; suppression de `.couverture*`, `.cv*` et
  `.carte-lien`. `print.css` nettoyé.
- Accueil : nouvelle section **Parcours** (profil hybride, 06 / 13 / 04,
  bouton vers `parcours.html`) et section **Compétences** (intro, tags,
  bouton vers `competences.html`, méthode 3 étapes). L'ancienne section
  04 « Outils & méthode » est renommée et renumérotée.
- Validation : balises HTML équilibrées (accueil 51/51 `div`, 35/35 `a`,
  7/7 `section` ; portfolio 32/32 `div`, 33/33 `a`), accolades CSS 511/511
  et 15/15, aucune référence résiduelle à `.couverture`, `.cv` ou
  `.carte-lien`.
- Rendu contrôlé par captures Chrome headless : desktop 1440 px et mobile
  500 px (Chrome impose 500 px de largeur interne), sans débordement
  (`scrollWidth` 485 < 500).

### 2026-10-20 — Jalon 10

- **Accueil** : ajout de la photo de profil (`assets/img/photo-profil.jpg`,
  478×480) dans le hero, dans un cadre carré jaune ; les calques animés
  passent en `aria-hidden` pour laisser le portrait accessible.
- **portfolio.html** : fonds gris supprimés (seules les couleurs noir, blanc
  et jaune restent) ; projets triés par nature sous cinq titres de groupe
  (Identité & chartes, Édition & illustration, Web & code, Photographie,
  Savoir-faire) ; « Photo-Graphie » sur deux lignes pour éviter le
  chevauchement ; survol jaune.
- **html-css.html / demo.js** : formulaire de don centré, **remboursement
  fiscal à 66 %** affiché dynamiquement (y compris montant libre), contenus
  de cartes centrés, un seul logo GitHub, ajout de **Docker & VPS** et
  **Bash** (icônes `docker.svg`, `bash.svg`).
- **competences.html / competences.js** : « La matrice » devient deux onglets
  **Graphiste** (matrice projets × logiciels) et **Développeur** (HTML, CSS,
  JS, Tailwind, WordPress, Elementor, Divi, VS Code, Cline, GitHub Pages,
  Docker/VPS, Bash).
- **parcours.html** : cadre de contraste autour des étapes communication /
  graphisme (Bac+2 communication web, écriture, consultant marketing,
  école d'art) et section **Prochaine étape** (Python & SQL).
- **a-propos.html** supprimée ; liens retirés de la barre latérale et du
  footer des 14 pages ; `nav-fin` parcours → contact ; sitemap et README
  mis à jour.
- **contact.html / contact.js** : formulaire avec champ « Vous êtes ? »,
  mention « disponible immédiatement », carte Google de la place de
  Guignies et calcul de distance/durée par adresse d'entreprise (Photon +
  OSRM, sans clé API) ; un seul bouton « copier l'e-mail » (`nav.js`).
- Validation : `node --check` OK sur les quatre scripts, accolades CSS
  équilibrées (554/554), structure HTML validée sur les 14 pages.

### 2026-10-20 — Retour vers le site depuis les PDF

- **Constat mobile** : dans la lightbox PDF, l'`<iframe>` capte les gestes et
  le petit bouton `×` reste le seul retour ; le lien de téléchargement était
  placé dans la zone défilante.
- `assets/js/viewer.js` : nouvelle barre `.visionneuse-actions` placée **hors**
  de la zone défilante, contenant un bouton **« ← Retour vers le site »**
  (ferme la lightbox, rend le focus au déclencheur) et le lien
  « Télécharger le PDF ». La barre est masquée pour les images.
- `assets/css/style.css` : styles `.visionneuse-actions`, `.visionneuse-retour`,
  `.visionneuse-telecharger` (jaune/noir/blanc, rectangles, aucun arrondi) ;
  sous 640 px, les actions passent en colonne pleine largeur (cible tactile).
- Validation : `node --check` OK ; test headless Chrome (ouverture du PDF,
  iframe présente, actions visibles, bouton hors zone défilante, fermeture au
  clic, actions nettoyées, aucune action sur les images) ;
  `verifier-jalon8.py` : 14 pages, 595 liens locaux OK, CSS OK.

### 2026-10-20 — Markdown dans la Démo et les Compétences

- `html-css.html` : nouvelle 9ᵉ carte de démonstration « Markdown » (onglets
  « Résultat / Code ») ; le rendu présente un titre 1, un titre 2, de
  l'italique, une citation, du code inline et un tableau ; le panneau Code
  contient le Markdown brut correspondant. Intro passée de « Huit » à
  « Neuf », descriptions et chapô mis à jour.
- `competences.html` : tuile `.dev-outil` « Markdown » (sigle MD) ajoutée dans
  l'onglet Développeur (12 → 13 outils) et « Markdown » ajouté au texte de la
  passerelle.
- `assets/css/style.css` : bloc `.demo-markdown` (titres, `em`, `code`,
  `blockquote`, `table`), scopé, sans arrondi ni couleur hors charte.
- Validation : `verifier-jalon8.py` (14 pages, 595 liens, CSS OK) ; test
  headless Chrome : onglets Markdown, retour Résultat, 2 lignes de tableau,
  Markdown brut présent, tuile Compétences visible, aucun débordement.

### 2026-10-20 — Câlins tristes et espacement de la frise

- **L'îlot Câlins** : copie de `calin triste voit enfant mourir.webp` et
  `pluieurs calins triste.webp` vers `assets/img/lilot/calin-triste.webp` et
  `calins-tristes.webp` (929×585) ; ajout de deux vignettes `.apercu--blanc`
  dans la galerie « Les mascottes » (légendes, alt, dimensions,
  `loading="lazy"`, lightbox) et mise à jour de l'intro.
- **Parcours** : `.frise-entree` reçoit
  `margin-bottom: clamp(2.4rem, 5vw, 3.4rem)` (et `margin-bottom: 0` sur
  `:last-child`), le `padding-bottom` étant retiré ; `.frise-entree--comm` ne
  conserve que son padding uniforme de cadre. La séparation est donc à
  l'extérieur de la bordure, pas à l'intérieur.
- Validation : `verifier-jalon8.py` (597 liens, CSS OK) ; Chrome headless :
  8/8 images chargées, lightbox du câlin triste OK, 0 débordement ;
  `margin_base` = `margin_comm` = 38,4 px, `padding_bottom` de base = 0,
  écart entre points = 170 px.

## Points ouverts

- Confirmer l'outil réel du business plan Sosse (Illustrator vs InDesign) —
  « Illustrator » est affiché partout depuis le Jalon 6.
- GitHub Pages : build `built` à revérifier après le push du Jalon 9.

### 2026-10-20 — Canva et documents de candidature

- `competences.html` : 7ᵉ carte `.carte-competence` « Canva » (sigle Ca,
  création rapide & réseaux sociaux) avec accordéon « Repères techniques » et
  lien vers `html-css.html#outils-titre` ; compteurs passés de six à sept
  (meta, og, hero, stat `07`, intro « Sept cartes »).
- `html-css.html` : 9ᵉ tuile `.outil` « Canva » dans « Environnement & outils »,
  logo monochrome `assets/img/outils/canva.svg` ; « Canva » ajouté au chapô et
  aux meta descriptions.
- Cohérence : `index.html` (hero-note « 7 logiciels », intro « Sept logiciels »,
  tag Canva), `portfolio.html` (carte Compétences, « 7 logiciels »), `README.md`.
- Documents de candidature : déplacement de `docs/CV Charge de com.pdf` et
  `docs/lettre motivation com gen.pdf` vers
  `assets/fichiers/candidature/cv-volpe-calogero.pdf` (123 Ko) et
  `lettre-motivation-volpe-calogero.pdf` (120 Ko), en kebab-case.
- `parcours.html` : bloc `.cta` « CV & lettre de motivation » juste après
  « Métiers visés », deux boutons (`.btn--noir` CV, `.btn--blanc` lettre) avec
  libellés explicites `(PDF, 123 Ko)` / `(PDF, 120 Ko)`.
- `contact.html` : bloc `.candidature` sous le formulaire, deux boutons
  `.btn--contour` avec les mêmes libellés ; CSS `.candidature`,
  `.candidature-actions`.
- Matrice « projets × outils » inchangée : Canva n'est utilisé dans aucun projet.

### 2026-10-20 — Mise à jour du CV et de la lettre de motivation

- Nouvelle version des deux PDF depuis `docs/CV communication.pdf` et
  `docs/Lettre motivation communication.pdf`, publiée sous les noms
  kebab-case `cv-volpe-calogero.pdf` (125 Ko) et
  `lettre-motivation-volpe-calogero.pdf` (448 Ko).
- Métadonnées corrigées : le titre interne (`/Title` et XMP `dc:title`)
  reprend le nom exact du fichier, au lieu de « Plan de travail 11 » /
  « Plan de travail 21 » affiché dans l'onglet du navigateur.
- Réécriture PyMuPDF contrôlée : texte et rendu 150 dpi strictement
  identiques aux sources ; une seule page par document.
- Libellés de taille mis à jour dans `parcours.html` et `contact.html`
  (`(PDF, 125 Ko)` / `(PDF, 448 Ko)`).

### 2026-10-20 — Secondes versions du CV et de la lettre de motivation

- Nouvelles versions depuis `docs/cv communication.pdf` (18:36) et
  `docs/lettre motivation communication.pdf` (18:37), publiées sous
  `cv-volpe-calogero.pdf` (126 Ko) et `lettre-motivation-volpe-calogero.pdf`
  (120 Ko).
- Titres internes (`/Title` et XMP `dc:title`) à nouveau alignés sur le nom
  exact du fichier ; plus de « Plan de travail 11 / 21 ».
- Réécriture PyMuPDF contrôlée : texte et rendu 150 dpi identiques aux
  sources ; une page par document.
- Libellés de taille actualisés dans `parcours.html` et `contact.html`
  (`(PDF, 126 Ko)` / `(PDF, 120 Ko)`).



### 2026-10-20 — Refonte accueil, parcours, projets et contact

- `index.html` : suppression de la section « Aperçu réel » ; section
  **Parcours** déplacée avant **Projets** ; numérotation 01 En chiffres,
  02 Profil, 03 Sélection, 04 Savoir-faire. L'ancienne section « Méthode »
  (qui parlait de l'identité du site) est remplacée par **cinq blocs
  cliquables** : 07 logiciels → `competences.html#logiciels-titre`,
  09 démonstrations → `html-css.html#briques-titre`, 07 projets →
  `portfolio.html`, 62 photos → `photographie.html`, 13 outils de
  développement → `competences.html#matrice-titre`. Survol « encre »
  (remplissage jaune montant), focus visible, responsive 5 → 3 → 2 colonnes.
- `index.html` hero : bouton « Me contacter » remplacé par « Mon parcours »
  (`#parcours`) ; portrait retiré et remplacé par une animation graphique
  de carrés (`.hero-graphisme`, translate/scale uniquement, pas de rotation,
  `prefers-reduced-motion` hérité). Note du hero mise à jour
  (« 7 projets · 9 démos · 7 logiciels · 62 photos »). CTA passé à
  « Un poste ? Parlons-en. ».
- `parcours.html` : la section « Profil » devient **« Qui suis-je »** avec
  la photo `assets/img/photo-profil.jpg` et un texte de profil ; grille
  `.qui-suis-je` (photo + texte + stats).
- `portfolio.html` : sélecteur de taille de cartes **Liste / Moyen / Grand**
  (`.vue-choix`, `data-vue` sur la grille, `assets/js/portfolio.js`,
  mémorisation `localStorage`), accessible (`aria-pressed`, focus).
- `competences.html` : suppression complète de la section « Les preuves »
  (101 lignes) ; « Passerelle » renumérotée 04 — Web ; meta descriptions
  nettoyées ; `competences.js` délesté du filtre de preuves.
- `contact.html` : un seul affichage de l'e-mail (le grand titre, transformé
  en lien `mailto:` pour que `nav.js` place l'icône de copie juste à côté) ;
  suppression du petit lien doublon ; « Pour un brief efficace » remplacé
  par **« Pourquoi me choisir ? »** ; hero orienté recrutement
  (« Un poste ? Écrivons-nous. »).
- `assets/css/style.css` : nouveaux blocs `.hero-graphisme`, `.chiffres`/
  `.chiffre`, `.qui-suis-je`, `.vue-choix`, variantes `[data-vue]`, styles
  `.manifeste-titre a` et `.manifeste-titre .copy-email` (+ ~320 lignes).
- `README.md` mis à jour.
- Validation : `node --check` OK sur les 6 JS ; 0 id dupliqué ; liens
  locaux résolus ; sections équilibrées.

### 2026-10-21 — Nouvelle version du CV et de la lettre + langues

- Nouvelle version des deux PDF depuis `docs/cv communication.pdf` et
  `docs/lettre motivation communication.pdf` (fichiers du 21 octobre 2026,
  14:06), publiée sous `cv-volpe-calogero.pdf` (128 588 octets, 126 Ko) et
  `lettre-motivation-volpe-calogero.pdf` (123 529 octets, 121 Ko).
- Titres internes (`/Title` et XMP `dc:title`) alignés sur le nom exact du
  fichier ; réécriture PyMuPDF contrôlée (texte et rendu 150 dpi identiques,
  une page par document).
- Libellés de taille actualisés dans `parcours.html` et `contact.html`
  (`(PDF, 126 Ko)` / `(PDF, 121 Ko)`).
- `parcours.html` : bloc **« Langues »** ajouté dans la section « Qui suis-je »
  (01 — Portrait), entre le texte de profil et les statistiques :
  **Français — langue maternelle**, **Néerlandais (NL) — niveau B2**,
  **Italien — niveau B2**.
- `assets/css/style.css` : styles `.langues`, `.langues-titre` (carré jaune),
  `.langues-liste` (grille 3 colonnes → 1 sous 600 px), `.langue`,
  `.langue-nom`, `.langue-niveau` ; aucune quatrième couleur ni arrondi.
- Validation : `docs/verifier-jalon8.py` OK (14 pages, 593 liens locaux,
  sitemap, accolades CSS) ; contrôle Playwright 1440 px / 390 px (3 → 1
  colonne, `border-radius: 0`, console vide).
- Note : le PDF du CV indique « FR - C2 · NL - B2 » et ne mentionne pas
  l'italien ; les langues affichées sur le site suivent la demande
  (français langue maternelle, NL B2, italien B2).

### 2026-10-21 — Jalon 11 — version NL, sélecteur de langue et transparence IA

- Traduction complète des 14 pages en néerlandais dans `nl/` (+ `transparantie.html`),
  avec `lang="nl"`, `og:locale` `nl_NL`, chemins `../assets/…`, `hreflang`.
- `assets/js/lang.js` : détection `navigator.language`, redirection FR → NL pour
  un navigateur néerlandais, respect de `localStorage.lang`, sélecteur FR/NL
  dans la barre latérale, fermeture de la bannière (sessionStorage).
- Bannière de transparence sur toutes les pages ; texte NL (contenu 100 % IA, B2)
  et texte FR (usage de l'IA pour pallier les lacunes, sans revendiquer l'écriture).
- Pages `methode-ia.html` (FR) et `nl/transparantie.html` (NL) : procédure en
  5 cartes, exemples JavaScript/traductions/Python, contrôles avec les moyens
  de base, section professionnalisme.
- JS bilingue (`nav.js`, `viewer.js`, `demo.js`, `photos.js`, `contact.js`).
- CSS : composants `.bandeau-transparence`, `.lang-switch`, `.ia-*`, responsive
  et impression ; `print.css` masque la bannière.
- `sitemap.xml` (28 URL), `README.md`, `memory-bank/` mis à jour.
- Validation : `node --check` OK (9 fichiers) ; `docs/verifier-jalon11.py` :
  30 pages, 0 erreur HTML, 0 H1 multiple, 0 ID dupliqué, 0 lien cassé,
  0 image sans `alt`/dimensions/`loading`, CSS équilibré.
- Contrôle Playwright : bannière FR/NL, sélecteur FR↔NL, détection automatique
  d'un navigateur néerlandais, rendu mobile, fermeture de la bannière et
  récapitulatif du don NL — tout OK, console sans erreur.
- Décision : pages NL statiques séparées (et non i18n JS) pour le SEO et la
  robustesse ; pas de redirection automatique NL → FR pour préserver l'indexation.

### 2026-10-21 — Transparence IA rééquilibrée vers le 100 % humain

- `methode-ia.html` réorganisée : hero « Le design est 100 % humain. Le code,
  je l'assiste. » ; section 01 « Ce que je fais moi-même, à 100 % » (humain
  irremplaçable ; couleurs, formes, dessins, polices, logos, éléments graphiques,
  retouches photo, tous les projets) ; section 02 « Ce que je délègue à l'IA »
  (JavaScript, Python, traduction FR → NL ; HTML/CSS et Tailwind écrits à la
  main, l'IA seulement pour vérifier une solution, corriger une syntaxe ou
  répéter une tâche).
- Exemples ajoutés : correction de CSS (erreur de syntaxe) et répétition d'une
  ligne dans les 15 pages ; exemples JavaScript, traduction et Python conservés.
- Bandeau `.bandeau-transparence` : padding réduit (0,7 → 0,3 rem), texte court
  « Transparence avec l'IA : quand je l'utilise ? » sur les 15 pages FR.
- Nouvelle étiquette `.etiquette-humain` (carré jaune, Space Mono) « Créé par
  humain » sur les 7 cartes projets de `portfolio.html` (sauf « Compétences »)
  et mention globale en tête de `photographie.html`.
- Correctif : grille `.ia-etapes` passée de cellules séparées à des cartes
  bordées (suppression du bloc gris laissé par la 5e carte).
- Validation : `docs/verifier-jalon11.py` (30 pages, 0 erreur, CSS 685 accolades),
  contrôle Playwright desktop/mobile et thème clair (7 étiquettes, mention
  présente, console vide).
- Note : la version NL (`nl/transparantie.html` + bandeau NL) reste inchangée et
  devra être réalignée dans un second temps.

### 2026-10-21 — Refactorisation CSS en modules

- Découpage de `assets/css/style.css` (4 742 lignes, 89,7 Ko) en 8 fichiers :
  `style.css` (entrée `@import`), `tokens.css`, `base.css`, `layout.css`,
  `composants.css`, `pages.css`, `demo.css`, `responsive.css`.
- Fusion des 29 blocs `@media` en 9 (ordre décroissant de largeur), avec
  vérification de la cascade sur les sélecteurs présents dans plusieurs
  breakpoints (`.preuves`, `.chiffres`, `.galerie-photo`, `.galerie-doc`,
  `.visionneuse-telecharger`, `.methode--metiers`).
- Contrôle d'intégrité : 2 503 déclarations conservées, accolades équilibrées
  sur chaque fichier, accents UTF-8 intacts, aucune page HTML modifiée.
- Mise à jour de `.clinerules` (structure multi-fichiers + ordre d'import) et
  de `README.md`.
- Décision : chargement par `@import` dans `style.css` (zéro modification des
  30 pages) plutôt que plusieurs balises `<link>` ; les fichiers restent dans
  `assets/css/` et `print.css` est inchangé.


### 2026-10-26 — Titre Graphiste multimédia (RNCP37064) et galerie de résultats

- Nouveau document officiel : `docs/Résultats définitifs_Graphiste multimédia_RNCP37064_Session juin 2026..pdf`
  (7 pages, STUDI). Décision du jury : « Admis(e) au Titre ». Bloc 1 validé
  cette session ; blocs 2 et 3 validés sur une session antérieure.
- Conversion des 7 pages en WebP 150 dpi (1241×1754) dans
  `assets/img/diplome/resultats-page-01.webp` … `-07.webp` : aucun PDF publié,
  consultation seule (pas de téléchargement).
- `assets/js/viewer.js` : nouveau type `galerie` (`data-galerie="a|b|c"`). Image
  pleine largeur défilable, navigation ← →, compteur « 1 / 7 », clavier ← →
  et Échap. Le mode PDF existant (iframe + téléchargement) reste inchangé.
- CSS (`pages.css`, `responsive.css`) : `.visionneuse-contenu--galerie`,
  `.visionneuse-galerie-nav`, `.visionneuse-galerie-bouton`,
  `.visionneuse-galerie-compteur`.
- `competences.html` / `nl/competences.html` : nouvelle section
  « 05 — Certification / Certificering » (Titre officiel) — couverture + bouton
  « Consulter les résultats (7 pages) » + 3 blocs (B1, B2, B3) rédigés depuis le
  PDF. Intro du hero mise à jour.
- `parcours.html` / `nl/parcours.html` : entrée de frise « Bac+2 communication
  web » remplacée par « Graphiste multimédia — Titre RNCP37064 » (STUDI, session
  juin 2026, admis) + bouton de consultation ; hero, portrait et métier visé mis
  à jour.
- `index.html`, `contact.html` et versions NL : « Bac+2 communication web »
  remplacé par le titre RNCP37064 ; note et lien vers les résultats sur l'accueil.
- Correctif responsive préexistant : `.matrice-enveloppe { contain: layout; }`
  supprime l'overflow horizontal de la matrice sur mobile (390 px), sans casser
  son défilement interne.
- Validation : `node --check` OK ; parseur HTML (8 pages modifiées) OK ;
  Playwright desktop 1440 et mobile 390 : galerie 1/7 → 2/7 → 3/7, Échap, images
  1241×1754 chargées, console sans erreur, `scrollWidth` 390/390.


### 2026-10-26 — Passe responsive & expérience visiteur

- Audit Playwright 9 pages × 320/360/390/480/640/768/820/1024/1440 : 0 débordement
  horizontal (le socle était déjà sain).
- Lisibilité mobile (≤ 640 px) : `.nav-libelle` 8 → 10 px ; `.competence-role`,
  `.demo-onglet`, `.doc-actions .btn` 9,9 → 11 px ; `.bandeau-transparence-texte`
  10,9 → 12 px.
- Cibles tactiles ≥ 44 px : `.doc-actions .btn`, `.demo-onglet`,
  `.bandeau-transparence-fermer`, `.copy-email`, `.back-to-top`, `.footer-nav a`,
  `.competence-liens a`, `.visionneuse-galerie-bouton`, `.visionneuse-fermer`.
  Menu bas : `.theme-toggle` et `.lang-switch` à 2,7 rem sous 460 px (items
  élargis à 39/46/51 px sur 320/360/390).
- Galerie diplôme : nouveau bouton **1:1 / Ajuster** dans `viewer.js`. Image à sa
  taille native (1241 px), défilement horizontal + vertical complet (max
  scrollLeft 912 px mobile, 171 px desktop). Correctif de centrage :
  `justify-items: start` + `margin-right: auto` sur l'image zoomée.
- `touch-action: manipulation` ajouté aux contrôles (`base.css`) ;
  `overscroll-behavior: contain` sur `.visionneuse-contenu--galerie`.
- Validation : `node --check` OK ; CSS équilibré (327/97/33 accolades) ;
  Playwright mobile/desktop/NL : zoom OK, cibles 44 px, polices ≥ 10 px,
  0 débordement, console vide.

### 2026-12-02 — Jalons 13, 14 et 14B — Refonte sobre, parcours 2026, compétences élargies

- **Nouvelle charte** : fond blanc, texte noir, ambiances `#E8F0FA` / `#F7F9F2`
  réservées aux fonds, actions vert `#C4D6B0` (survol `#B2C79B`, actif `#9EB686`)
  et bleu `#C3D8EC` (survol `#AFC9E2`, actif `#9BB9D6`). `tokens.css` réécrit ;
  thème clair par défaut, thème sombre optionnel `[data-theme="sombre"]`.
- 123 `var(--jaune)` renommés en `var(--vert)` dans les modules CSS ; `--jaune` supprimé.
- **Cartes** : `border-top: 5px` d'une teinte plus foncée que l'ambiance +
  `border-radius: 0 0 30px 30px` (`.carte-projet`, `.carte-competence`,
  `.carte-livrable`, `.methode-etape`, `.stat`, `.chiffre`, `.cta`, `.dev-outil`,
  `.doc-vedette`, `.preuve`, `.ia-etape`, `.nav-fin-lien`, `.qui-suis-je-photo`,
  `.frise-entree--comm`). Les grilles `gap: 1px` passent à de vrais espacements.
- **Décorations supprimées** : `hero-visuel`, `hero-calque`, `hero-carre`,
  `hero-graphisme` (HTML + CSS), aplats de `carte-index`, `methode-num`,
  `marque-sigle`, `competence-sigle`, `dev-outil-sigle`, `carte-livrable-numero`,
  puces carrées, marqueurs de frise (trait de 2 px), séparateurs `■` du bandeau.
- **Boutons** : `.btn--noir` → `.btn--principal` (vert), `.btn--blanc` →
  `.btn--secondaire` (bleu), `.btn--contour` en filet fin ; survol et actif plus foncés.
- **Thème** : script inline des 30 pages inversé, `theme-color` `#FFFFFF`, `nav.js` inversé.
- **Parcours FR + NL** : 10 étapes. Retirés : Dessinateur projeteur, Technicien
  adjoint, Faculté Saint-Louis, Retour en Belgique / Verhuizing. Ajoutés :
  Conforama (juin-sept. 2026), Elior (mars 2025-mars 2026), freelance
  (mai 2022-janv. 2025), Belle Pizza (2016-2022), cuisinier (2007-2016).
  Compteurs 13 → 10.
- **Compétences FR + NL** : 28 entrées (7 cartes historiques + 8 logiciels métier
  + 13 outils web), `data-domaines`, filtre accessible (`galerie-barre`,
  `aria-pressed`, compteur `aria-live`). `competences.js` gagne
  `initialiserFiltresLogiciels()`. Compteurs 7 → 28.
- **Règles** : `.clinerules` et `README.md` mis à jour (palette, filets, arrondis).
- **Validation** : `node --check` OK sur 9 JS ; accolades CSS équilibrées ;
  31 cartes et 28 `data-domaines` par page Compétences ; captures Chrome headless
  1440 px (accueil, compétences, parcours).
- **Reste à faire** : `docs/audit-charte-graphique.md` et les scripts
  `verifier-jalon6.py` / `verifier-jalon8.py` interdisent encore tout
  `border-radius` > 0 ; jalon 15 (migration `portfolio.calogero-volpe.eu`) reporté.



### 2026-12-02 — Correctifs refonte 2 : contexte chromatique, pastilles, frise numerotee

- **Sections monochromes** : `.section--bleu` / `.section--vert` posent
  `--carte-fond`, `--carte-action(-survol/-actif)` et `--carte-filet`. Toutes les
  cartes, boutons, badges et survols en decoulent ; plus aucun melange bleu/vert.
- **Filets de cartes** : `#3975BA` (bleu) et `#A1B784` (vert), jamais noirs et
  inchanges au survol.
- **Menu** : actif en pastille bleue sans bordure, items inactifs blancs, survol
  en pastille bleu clair ; theme et FR/NL alignes.
- **Boutons** : pastilles `border-radius: 50px`, `padding: 5px 20px`, sans bordure.
- **Hero d''accueil centre** : titre, intro, boutons et note ; plus d''animation laterale.
- **Cartes projets** : survol limite au changement de fond (transforms supprimes).
- **Bordures noires** supprimees des composants ; filets fins de structure conserves.
- **Frise** : ligne et marqueurs retires, numeros 01-10 dans des cercles parfaits.
- **Langues** : neerlandais et italien en C1 (FR + NL), bandeau NL aligne.
- **Accueil** : liens `./` (FR) et `../` (NL), `nav.js` adapte.
- **Diplome** : `docs/Diplome.pdf` converti en `assets/img/diplome/diplome-page-01.webp`
  (1755x1242, date de naissance masquee) ; il devient la couverture du « Titre
  officiel », les resultats du jury restant accessibles par bouton (FR + NL) et
  depuis le parcours.
- **Regles** : `.clinerules` et `README.md` mises a jour.
- **Validation** : `node --check` OK, accolades CSS equilibrees, captures Chrome
  headless 1440 px (accueil, competences, parcours).

### 2026-12-02 — Finitions : mode sombre, onglets, portfolio, parcours

- **Mode sombre** : `.hero-titre .surligne` repasse en `var(--texte)` (titre lisible) ;
  `--carte-fond-survol` dedie au sombre (`#1E2A38` bleu, `#232A20` vert) et filets
  eclaircis (`#5B7FA6`, `#8FA873`) ; `.carte-projet--vedette` separee de la regle de
  survol (elle ne reste plus sur un fond actif).
- **Onglets de la matrice** : `border-radius: 0`, sans bordure, couleur de contexte
  (plus de vert fige par `demo.css`, qui ecrasait `pages.css`).
- **Page Demo** : toutes les sections en `section--bleu`, `var(--vert)` residuels de
  `demo.css` passes en `var(--carte-action)`.
- **Portfolio** : vue « Grand » supprimee, `data-vue="moyenne"` par defaut,
  `VUES = ['moyenne','liste']`.
- **Competences** : texte et bouton du « Titre officiel » centres.
- **Parcours** : numeros de frise retires (annees en repere) ; section « Experience »
  (5 emplois) + nouvelle section « Formations » (4 entrees discretes) ; Bac Pro
  dessinateur projeteur retire (FR + NL) ; sections renumerotees ; stats
  `06 / 05 experiences / 04 formations / 04 metiers`.
- Validation : `node --check`, accolades CSS, captures Chrome headless clair et sombre.
