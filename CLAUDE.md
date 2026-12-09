# Site de Lili Rouzier

Site vitrine de Lili Rouzier, community manager freelance (EI) dans les Hauts-de-France. Domaine visé : lilirouzier.com. Dépôt : `ar-conseil/lili-rouzier`, servi par GitHub Pages, sans étape de build.

Brief complet : `~/Downloads/PROMPT_SITE_LILI.md`. Sources de contenu validées : `contenus/sources.md` (notes privées, non versionnées, sur le Mac d'Antonin). Médias originaux : `~/.lili/site/medias/` (photos fournies, visuels de l'ancien site Wix).

## Où on en est

- Étape 2 faite : Antonin a choisi la **piste C, le studio** (21/11/2026). Les pistes A et B restent dans `pistes/` pour mémoire (exclues par `robots.txt`).
- Étape 3 faite : site complet avec emplacements `[À COMPLÉTER]`.
- Reste : étape 4 (médias et missions par client), puis branchement de lilirouzier.com. Pas de page d'adieu ni de redirection Wix : Antonin ferme le site Wix (21/11/2026). Domaine lilirouzier.com : acheté chez Wix le 11/11/2023, payé jusqu'au 11/11/2029, DNS chez Wix, aucun site branché dessus (404). Aucun reçu dans la boîte Gmail d'Antonin : probablement sur le compte Wix de Lili. Le transférer (ou au moins changer ses DNS) avant de fermer le compte Wix. lilirouzier.fr est libre.
- Dépôt public `ar-conseil/lili-rouzier`, préversion sur https://ar-conseil.github.io/lili-rouzier/ (avec les encadrés à compléter). Fichier `CNAME` (lilirouzier.com) ajouté le 04/12/2026, le jour du branchement du DNS chez Scaleway.
- Aperçu local : `python3 -m http.server 8742` à la racine, puis http://localhost:8742/

## Structure

- `index.html` : accueil. `realisations/<marque>/` : une étude de cas par client. `mentions-legales/`, `confidentialite/`, `404.html`. Pas d'espace client sur ce site (décision d'Antonin, 22/11/2026) : ni page ni section. Seule exception, à sa demande du 09/12/2026 : bouton « Espace clients » (`.bouton.fil`) en haut à droite de chaque en-tête, vers le studio https://studio.lilirouzier.com/.
- `assets/site.css` et `assets/site.js` : styles et scripts du site (pas d'étape de build). `assets/base.css` et `assets/base.js` ne servent plus qu'aux pistes.
- En-tête et pied de page sont recopiés dans chaque page : toute modification se fait partout.
- Chemins relatifs partout (le site doit marcher aussi sur `ar-conseil.github.io/lili-rouzier/`), sauf `404.html` en chemins absolus.
- `outils/partage.html` : source de l'image de partage `assets/img/partage.jpg` (capture 1200 × 630 avec Chrome sans interface).
- Formulaire de contact : envoi par FormSubmit en attendant le cockpit (`assets/site.js`, constante `ALIAS`). Activé par Lili le 21/11/2026 (alias renseigné). Champ piège `_honey` et un envoi par minute. Une nouvelle activation sera peut-être demandée par FormSubmit au passage sur lilirouzier.com.

## Passage sur lilirouzier.com (branché le 04/12/2026)

- 04/12/2026, avec l'accord écrit d'Antonin : zone DNS créée chez Scaleway (organisation et projet « Lili Rouzier », distincte de celle d'Evoa) avec les enregistrements GitHub Pages et, par précaution, ceux de Google ; serveurs de noms passés de Wix à ns0/ns1.dom.scw.cloud ; renouvellement automatique activé ; fichier `CNAME` ajouté. Reste : HTTPS forcé dans les réglages Pages une fois le certificat prêt, fiche Google Business, nouvel essai du formulaire.

- Transfert de lilirouzier.com de Wix vers **Scaleway** (choix d'Antonin). Code de transfert demandé le 21/11/2026, envoyé à la boîte Gmail de Lili ; c'est Antonin qui le saisit chez Scaleway. Commande payée le 21/11/2026 (projet Scaleway « Lili Rouzier », 12,34 €), opération « Transfer domain » en attente ; la zone DNS n'est modifiable qu'une fois le transfert terminé. Penser à activer le renouvellement automatique (désactivé par défaut) et à vérifier la date d'échéance réelle. Les deux sites Wix sont dans la corbeille (conservés 90 jours) ; l'ancienne adresse wixsite répond 404.
- Le domaine porte des e-mails Google (Google Workspace probable) : à recopier tels quels dans la zone DNS Scaleway, sinon la messagerie de Lili est coupée.
  - MX : 10 aspmx.l.google.com. / 20 alt1.aspmx.l.google.com. / 30 alt2.aspmx.l.google.com. / 40 alt3.aspmx.l.google.com. / 50 alt4.aspmx.l.google.com.
  - TXT : `v=spf1 include:_spf.google.com -all` et `google-site-verification=OqxMD231dSsMihNKXdxbPXWT8Dky1thdWkMqzaDv95s`
- Pour GitHub Pages : A @ 185.199.108.153 / .109.153 / .110.153 / .111.153 ; AAAA @ 2606:50c0:8000::153 / 8001 / 8002 / 8003 ; CNAME www → ar-conseil.github.io.
- Fiche Google Business de Lili : lien du site remplacé le 21/11/2026 par https://ar-conseil.github.io/lili-rouzier/ (provisoire) ; à repasser sur https://lilirouzier.com/ après le branchement.
- Une fois le DNS en place : fichier `CNAME` (lilirouzier.com), domaine personnalisé dans les réglages Pages, HTTPS forcé, 404 et liens à revérifier, réactivation FormSubmit probable.

## Contenus ajoutés (22/11/2026)

- Section « Sur mon Instagram » : 8 publications de @lilipointcom (`assets/img/insta/`, originaux dans `~/.lili/site/medias/instagram/`), chaque vignette renvoie à la publication.
- Photo pleine largeur de Lili au travail (`lili-cafe-*`), tirée de sa publication Instagram du 15/12/2023.
- Témoignage de Fatou Keita (CEO My French Beauté), publié par Lili sur Instagram le 22/10/2021 (publication CVVYTJpMyZ1), ajouté au carrousel des avis avec l'accord d'Antonin (22/11/2026). My French Beauté n'est pas dans le bandeau des marques : accord à demander avant.

## Photos du café (22/11/2026)

- Six photos de Lili dans un café (tailleur kaki), envoyées par Antonin, originaux 1067 × 1600 dans `~/.lili/site/medias/photos/lili-cafe-*.jpg`. Même séance que la grande photo `lili-cafe-*` déjà en place. Photographe inconnu : crédit `[À COMPLÉTER]` dans le pied de page et les mentions légales.
- Emplacements : `lili-cafe-table` dans la méthode (à la place de `lili-rue`), `lili-cafe-portrait` dans « Qui je suis » (à la place de `lili-studio-tabouret`), `lili-cafe-vitre` et `lili-cafe-portrait-nb` en duo décalé entre les avis et les questions (`.duo`), `lili-cafe-fauteuil` (au téléphone) sous les coordonnées du contact (`.contact-photo`).
- `lili-cafe-tasse` (queue de cheval, tasse) n'est pas utilisée : trop proche de la grande photo du café. `lili-rue` et `lili-studio-tabouret` restent dans `assets/img/` si on veut revenir en arrière.

## Site allégé (09/12/2026)

- Décision après l'audit des textes : « le minimum d'info », « on va trop loin », « c'est juste une interface pour prendre contact ». Choix retenu : toutes les sections restent, chacune réduite à une ligne, sans promesse ni détail.
- Services, étapes de la méthode et valeurs : les titres seuls. « Qui je suis » : une phrase et la signature. Questions : réponses d'une ligne (le bloc FAQPage en tête de page doit rester identique). Contact : plus de ligne « Je réponds… ». Message d'envoi sans « très vite ».
- Menu « Clients » et bouton « Quelques clients » à la place de « Réalisations ». La liste des clients de l'accueil n'est plus cliquable (`div.ligne` à la place des liens, même animation de couleur au survol). Les cinq pages `realisations/<marque>/` restent dans le dépôt mais sans lien, en `noindex` et hors de `sitemap.xml` : à rebrancher seulement si Lili fournit les missions.
- Ne pas rajouter de texte descriptif ni d'engagement sans demande explicite.

## Page d'atterrissage (09/12/2026)

- Demande du 09/12/2026 : le site est une page d'atterrissage où le visiteur laisse son e-mail pour être recontacté. Le grand formulaire (nom, entreprise, réseaux, budget, message) est remplacé par un seul champ e-mail (`form.rappel`), présent deux fois : dans l'accueil, à la place des deux boutons, et dans le contact, avec la photo `lili-cafe-fauteuil` à droite.
- Même envoi FormSubmit (`form[data-contact]` dans `assets/site.js`) : le message reçu contient l'e-mail et « Souhaite être recontacté(e) ». Champ piège et un envoi par minute conservés. Page Confidentialité mise à jour (seul l'e-mail est collecté).

## Brief « landing page » de Lili (09/12/2026)

- Le 09/12/2026, un brief complet a été collé dans la conversation : landing page en six sections, avec ses titres entre guillemets et des mots-clés de référencement. Il remplace la consigne « site allégé » pour les textes : les titres et phrases cités dans le brief sont repris tels quels (y compris « Développez votre visibilité », « attirer de nouveaux clients »), le reste est écrit dans la voix de Lili.
- Ordre de l'accueil : accueil (H1 « Community manager freelance / Développez votre visibilité sur les réseaux sociaux », deux boutons), À propos (`.valeurs.atouts`, cinq points), prestations (`ul.lignes.prestations`, quatre blocs avec `ul.details`), photo du café, « Une communication qui vous ressemble » (`.pourquoi`, fond rose pâle), méthode en trois étapes (`.parcours.trois`, verticale : le rail horizontal ne s'active qu'à partir de quatre étapes), puis Instagram, avis, duo, questions, contact et, tout en bas, « Quelques clients ».
- Pas de bandeau défilant (retour du 09/12/2026 : « ça ne fait pas pro ») : le bandeau des marques (`.bandeau`) et la bande de texte des prestations (`.bande-texte`) ont été retirés de l'accueil. Leurs styles et leur script restent, inactifs. Ne pas remettre de texte ou de logos qui défilent.
- « Quelques clients » (`#realisations`, `ul.generique.simple`) : placée tout en bas, après le contact, avec la liste dictée le 09/12/2026 : Aushopping Noyelles, Palomano, Myosotis, Holimama, Caroline Poissonnier, Maison Maud, Voice In, Move Your Fit. Noms en texte seulement, sans logo ni couleur (aucun accord de logo pour les nouvelles marques). Nhood et Les Entrées de la Mer ne sont plus citées sur l'accueil.
- Contact : champ e-mail seul, bouton « Demander un devis ». Pas d'adresse e-mail affichée (règle « jamais en clair »), alors que le brief en demandait une.
- Design : le brief demande des « couleurs douces », mais le design sombre est conservé (décision du 09/12/2026 : « Garde le sombre ») ; seule la section `.pourquoi` est en rose pâle. Non tranché : les sections hors brief (clients, Instagram, avis, questions) ont été conservées. La mention « depuis douze ans » a disparu de la page (jamais confirmée).

## Mobile (22/11/2026)

- Refonte téléphone après retour d'Antonin : icône de menu (deux traits qui deviennent une croix), menu plein écran avec raccourcis Appeler / WhatsApp / Instagram, accueil photo au-dessus et texte dessous, bouton flottant « Parlons de votre projet » entre l'accueil et le contact, en-tête opaque au défilement.
- Pas d'effets d'apparition au défilement sur téléphone (fluidité) ; ils restent sur ordinateur.
- Lighthouse mobile accueil : 95 à 98 en performance, 100 ailleurs.

## Effets « studio » (22/11/2026)

- Dans `assets/site.js` (bloc « Effets studio ») et `site.css` : boutons qui grossissent légèrement au survol, flèche qui avance (Antonin veut du simple : ni remplissage rose, ni texte qui roule, 22/11/2026), ligne de la liste des clients qui se remplit et clignote à la couleur du client au survol (attributs `data-apercu-*`), titres révélés mot à mot (ordinateur), parallaxe de la photo d'accueil, zoom de la photo du café, valeurs qui glissent, bandeau des marques lié à la vitesse de défilement, Instagram en 3D, signature du pied de page qui s'écrit, grain photo léger, barre de progression, transitions entre pages (View Transitions).
- Troisième niveau (22/11/2026) : ouverture à la première visite (signature qui s'écrit puis rideau, une fois par session, `sessionStorage` « lili-intro »), grand bandeau de texte en contour (`.bande-texte`) qu'on attrape à la souris, dont chaque mot s'allume et mène au service du même nom, méthode en défilement horizontal épinglé sur ordinateur (`.methode.horizontale` : le script déplace la photo et la liste dans un `.rail`, l'étape en cours reçoit `.actif`, boutons d'étapes `.fil-etapes` et flèches `.fleches-etapes`, rail qu'on peut tirer, balayage gauche-droite de la souris ou du pavé tactile, flèches du clavier), photos qui apparaissent en fondu (Antonin trouve le fondu classe ; le volet lui semblait lent), vignettes Instagram qui arrivent en vol. Lighthouse : 98 téléphone, 99 ordinateur.
- Tout est coupé si `prefers-reduced-motion`. Survols seulement avec une souris. Pas de curseur personnalisé : Antonin n'aime pas (22/11/2026). Pas d'image qui apparaît au survol non plus (services, clients) : il veut des survols simples. Lighthouse après effets : 100 ordinateur, 98 téléphone.

## Recette Lighthouse (21/11/2026)

- Mesurée sur 5 pages (accueil, deux études de cas, mentions, confidentialité), mobile et ordinateur : accessibilité, bonnes pratiques et SEO à 100 partout ; performance de 98 à 100.
- Attention : sur le Mac d'Antonin, la protection NordVPN (Threat Protection) injecte un script de 139 Ko dans Chrome, ce qui fausse Lighthouse (accueil mobile mesuré à 93 à cause de lui). Mesurer soit avec PageSpeed Insights, soit via un serveur local qui imite GitHub Pages (gzip, `Cache-Control: max-age=600`, site sous `/lili-rouzier/`).
- GitHub Pages impose un cache de 10 minutes sur les fichiers : d'où le paramètre `?v=` sur `site.css` et `site.js`, à augmenter à chaque modification.

## Règle d'or : un site fait main

Antonin l'a demandé explicitement : le site ne doit pas avoir l'air fait par une IA. Chaque page doit pouvoir passer pour le travail d'un directeur artistique et d'un rédacteur humains.

### Voix
- Lili parle à la première personne, simplement, comme sur son ancien site (« Je vous écoute », « Dites-moi tout », « Envie de vous lancer ? »).
- Phrases courtes et concrètes. Une idée par phrase.
- Interdits : les antithèses « X, pas Y » ; les formules choc à deux points ; les triades d'adjectifs ; « Ce qui change tout », « Découvrez », « Boostez », « sur-mesure », « 360° », « passionnée » ; les émoticônes ; le tiret cadratin comme ponctuation.
- Registre soigné (retours d'Antonin, 09/12/2026) : il trouve les tournures orales ou télégraphiques « grossières » (exemple refusé : « Vous le relisez, on corrige, puis je programme »). Phrases complètes, vocabulaire précis, pas de « ça », « vite », « pour de vrai », « ce qui marche ». Pour une publication, dire « publiée » ou « en ligne », jamais « partie ».
- Pas de promesse absolue qu'une freelance seule ne peut pas tenir (« rien ne part sans votre accord », « quelqu'un répond », « à l'heure », « très vite »).
- Typographie française : apostrophe ’, guillemets « » avec espaces insécables, espace fine insécable avant ; : ! ?

### Visuel
- Interdits : petites étiquettes en capitales espacées au-dessus de chaque titre ; un mot en italique coloré dans chaque titre ; numérotation 01, 02, 03 systématique ; dégradés décoratifs, halos, flous, verre dépoli ; icônes génériques dans des ronds ; grilles de trois cartes identiques ; compteurs de chiffres ; boutons en pilule partout ; ombres molles sur tout.
- Polices écartées car vues partout : Inter, Geist, Instrument Serif, Bricolage Grotesque, Satoshi, Clash, Poppins, Playfair.
- À faire : partir du réel (signature manuscrite de Lili, ses photos, avis nommés et datés, crédits photo) ; une idée de mise en page par section ; un rythme irrégulier ; des couleurs prélevées dans ses photos.

### Vérité
- Ne jamais inventer une référence, un chiffre, un résultat ni un témoignage. Information manquante : `<span class="a-completer">[À COMPLÉTER : …]</span>`, bien visible.
- Avis Google : extraits exacts, non corrigés, avec nom et date. Un des cinq avis n'est volontairement pas affiché (raison dans `contenus/sources.md`).
- Les cinq marques (Nhood, Aushopping, Caroline Poissonnier, Les Entrées de la Mer, Move Your Fit) ont donné leur accord pour être citées avec leur logo (confirmé par Antonin le 21/11/2026). Toute nouvelle marque : accord d'abord.
- Caroline Poissonnier (deux n) : pas de logo, son nom reste en texte (décision d'Antonin, 21/11/2026). Ne pas utiliser le logo #LeaderKiff.
- Logos dans `assets/img/logos/` : silhouettes monochromes (masques CSS, classes `.logo-<marque>` dans `site.css`). Sources : sites officiels ; Nhood depuis Wikimedia Commons (CC BY-SA 4.0, crédité dans les mentions légales).
- Jamais l'adresse e-mail de Lili en clair dans le code.

## Identité

- Palette (prélevée dans les photos de Lili, reprise ensuite par son cockpit) : encre `#171513`, craie `#f4efe8`, rouge rayure `#d4202a` (texte sur clair : `#b3141e`), rose éclair `#f1b8be`, rose pâle `#f9e3e5`, gris `#6a635c`.
- Signature : `assets/img/signature-lili.png` (logo manuscrit repris de sa carte de visite), utilisée en masque CSS pour prendre n'importe quelle couleur.
- Polices auto-hébergées dans `assets/fonts/` (Fontshare, licence ITF gratuite, usage commercial autorisé) : **Boska pour les titres** (choisie par Antonin le 21/11/2026 parmi huit, à la place de Melodrama jugée trop fine), **Switzer pour le texte**. Melodrama et Tanker ne servent plus qu'aux pistes C et B.

## Technique

- HTML, CSS et JS maison. Images en AVIF et WebP, plusieurs tailles, toujours avec `width` et `height`.
- `prefers-reduced-motion` respecté partout. Accessibilité AA.
- Scripts de conversion d'images et de polices : à refaire à partir de `~/.lili/site/medias/` si besoin (Pillow, AVIF et WebP disponibles).
