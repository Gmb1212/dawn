# CLAUDE.md : instructions pour Claude Code (site Alpoya)

Ce dépôt est le thème Shopify **Dawn** de la boutique **Alpoya** (chaussettes en alpaga, marché français, alpoya.fr).

**Document de référence obligatoire :** `docs/guideline-alpoya-v1.0.md` (version texte du fichier Word `docs/Alpoya_Guideline_Shopify_Claude_Code_v1.0.docx`, qui fait foi en cas de doute). Lis-le avant toute tâche sur le site. Ce fichier-ci en résume les règles et ajoute les décisions prises après sa rédaction. En cas de contradiction, **les décisions datées ci-dessous l'emportent** sur le guideline.

## 1. Statuts des informations (guideline §0)

| Statut | Ce que tu dois faire |
|---|---|
| **VALIDÉ** | Appliquer tel quel. Ne pas modifier sans demande explicite de Paul. |
| **À DÉFINIR** | Ne jamais inventer. Placeholder visible : `[À DÉFINIR : ...]`. |
| **CONDITIONNEL** | Afficher uniquement quand Paul confirme le fait ; sinon masquer ou laisser en placeholder. |
| **PROPOSITION** | Peut être implémenté, mais le signaler à Paul pour validation. |

## 2. Règles absolues

- **Ne jamais inventer** : prix, % d'alpaga, délais, notes, nombre d'avis, témoignages, chiffres de performance, origine. Utiliser un placeholder.
- **Honnêteté commerciale** : les chaussettes sont fabriquées en Chine par un fournisseur. Jamais « fabriqué en France », « marque française » ambigu, drapeau français près du produit, ni domaine « alpoyafrance ». Ne pas mettre la fabrication en avant comme argument, ne jamais la masquer par une fausse origine.
- **Pas de** chiffres non prouvés (« 3x plus chaud »), promesses de santé, fausse rareté, faux compte à rebours, avis inventés ou copiés, photos IA présentées comme le produit, garantie annoncée mais non tenue, promesse de retours en France sans adresse en France.
- **Site 100 % en français, vouvoiement.** Remplacer tout texte de démonstration anglais de Dawn.
- **Paul est débutant** : à la fin de chaque tâche, expliquer en français simple, sans jargon, ce qui a été fait et ce qu'il doit fournir.

## 3. Méthode de travail (guideline §0.3)

1. Toujours partir de la **dernière version de `main`** : Shopify y renvoie automatiquement les modifications faites par Paul dans l'éditeur.
2. Travailler sur une branche, puis ouvrir une **pull request vers `main`**, titre clair en français. **Une seule modification cohérente par PR.** Paul fusionne lui-même.
3. **Ne jamais** publier le thème, lever le mot de passe de la boutique, modifier le thème Horizon (publié), dupliquer le thème `dawn/main` dans Shopify (perte du lien GitHub), ni toucher aux paiements, taxes ou réglages du compte Shopify.
4. Préférer les **réglages et sections natives de Dawn** ; section sur mesure seulement si Dawn ne permet pas le rendu.
5. Avancer **étape par étape** : ne faire que la tâche demandée, sans anticiper les suivantes.

### Point technique : `config/settings_data.json`

- Le fichier commence par un commentaire `/* ... */` ajouté par Shopify : ce n'est pas du JSON strict. Le conserver.
- Les réglages réellement utilisés par la boutique sont dans l'objet **`"current"`** (rempli par l'éditeur Shopify). Modifier `current`, pas seulement `presets`.

## 4. Identité (VALIDÉ)

- Nom : **Alpoya**. Signature : « Le confort, naturellement. » (logo, pied de page ; pas comme titre principal).
- Univers : cocooning, maison, cadeau (plaid crème, tasse, bois, kraft, lumière chaude). Montagne / Andes uniquement dans « Notre matière » (CONDITIONNEL : origine de la fibre à confirmer).
- Cible : **45-80 ans, frileux, souvent des femmes qui offrent**. Pas de randonneurs de 25-45 ans en image principale.
- Ton : direct, rassurant, une pointe d'humour, **jamais luxe**. Phrases courtes, mots du client (« pieds gelés », « ça gratte »).
- Design pour la cible : gros caractères, contrastes forts, boutons larges, parcours d'achat court, réassurance visible.

### Couleurs (VALIDÉ, ne pas en ajouter sans accord de Paul)

| Nom | HEX | Usage |
|---|---|---|
| Vert forêt | #263E34 | Logo, en-tête, titres, fonds sombres (section cadeau, barre d'annonce) |
| Argile | #B34D34 | **Réservée aux boutons d'achat** (texte blanc), promos, étoiles d'avis. Jamais décorative. |
| Ivoire | #F7F4ED | Fond principal |
| Beige alpaga | #D8C5AB | Encadrés, bordures, fonds doux |
| Blanc | #FFFFFF | Cartes produit, blocs sur fond ivoire |
| Anthracite | #252825 | Texte courant, fond du pied de page |

### Polices (VALIDÉ)

- Titres : **Lora semi-gras 600** (H1 44-56 px, H2 30-36 px sur ordinateur). Sur-titres et signatures : Lora italique.
- Texte : **DM Sans 400, 17 px minimum** (18 px conseillé). Boutons : DM Sans gras 700, 16-18 px. Prix : DM Sans gras 700 (~22 px).
- PROPOSITION : petits textes 14 px minimum ; mobile H1 ~32-36 px, H2 ~26-28 px, texte 17 px.

### Logo (VALIDÉ)

Fichiers : `alpoya-logo-horizontal` (en-tête, 180 px, déjà importé), `alpoya-logo-ivoire` (fonds sombres), `alpoya-icone-vert` (petits emplacements), `alpoya-pastille` (favicon, déjà importé). Ne jamais redessiner, déformer, recolorer ni ajouter d'effet. Logo toujours visible dans l'en-tête.

### Images

Uniquement de **vraies photos des vraies chaussettes**. Images IA : inspiration seulement. En attendant : blocs beiges avec `[PHOTO À VENIR : description de la scène]`. PROPOSITION : pas d'émojis, pas de dégradés criards, icônes en trait fin.

## 5. Décisions prises après le guideline v1.0

### 30/11/2026

- **Packs 1 / 3 / 6 paires** : de préférence **un seul produit avec plusieurs options** (pack, couleur, taille), **à condition** que les tailles, les couleurs et les stocks puissent être gérés correctement. Vérifier ce point et le signaler à Paul avant de construire l'offre.
- **Boutons d'achat** : argile #B34D34, texte blanc.
- **Boutons secondaires** et boutons qui ne sont pas des actions d'achat : **contour vert forêt #263E34**.
- **Placeholders** `[À DÉFINIR : ...]` : uniquement sur le thème en développement (`dawn/main`, brouillon). Ils ne doivent jamais apparaître sur un thème publié.
- **Chaussettes** : conserver leur design d'origine (double losange sur la jambe, rayures sur la pointe). **Pas de logo Alpoya sur le produit** pour l'instant.

## 5 bis. Structure du site VALIDÉE (30/11/2026)

Structure inspirée de l'**organisation** du concurrent Olive & Jet (oliveandjet.com), adaptée au guideline. Ne jamais reprendre leurs textes, images, design ou chiffres. Le guideline l'emporte toujours sur Olive & Jet. Paul a validé toute la structure ci-dessous, y compris les propositions.

### Exclu volontairement (contraire au guideline)

Promo permanente dans la barre d'annonce · chiffres non prouvés (« 3× plus chaud », nombres d'avis, paires vendues) · mention d'origine du pays du concurrent · sélecteur de pays / devises · bloc « Vous aimerez aussi » · offres « 2+1 » / « 4+4 » (les packs Alpoya sont 1 / 3 / 6).

### Site monoproduit : pages et adresses

| Page | Adresse (handle à utiliser dans Shopify) | Remarque |
|---|---|---|
| Accueil | `/` | |
| Fiche produit unique « Chaussettes en alpaga » | `/products/chaussettes-en-alpaga` | Couleurs noir / gris chiné |
| Idées cadeaux | `/pages/idees-cadeaux` | |
| Notre matière | `/pages/notre-matiere` | |
| Guide des tailles | `/pages/guide-des-tailles` | |
| Contact | `/pages/contact` | |
| FAQ complète | `/pages/faq` | |
| Avis clients | `/pages/avis` | Masquée tant qu'il n'y a pas de vrais avis |
| Panier | `/cart` | Tiroir latéral |
| Pages légales | Politiques Shopify | Mentions légales, CGV, retours et remboursements, confidentialité |

Pas de page « Tous les produits » : le menu « Chaussettes » mène directement à la fiche produit. **03/12/2026 :** page « À propos » ajoutée (étape 10 de la formation de Paul) : modèle `page.a-propos`, adresse `/pages/a-propos`, histoire écrite par Paul (15/12/2026). **Refaite le 15/12/2026 d'après la maquette de Paul** : section sur mesure `alpoya-histoire` (bandeau panoramique vert forêt, texte ivoire, portrait d'alpaga à gauche, titre « « Un petit alpaga, une grande ambition. » » et texte au centre, photo d'alpagas à droite ; empilé sur mobile ; photos et texte modifiables dans l'éditeur). Photos : fichiers Shopify `alpaga-portrait.jpg` et `alpagas-montagne.jpg` (images IA d'alpagas, illustration des animaux, pas du produit). Ancienne photo de chaussettes et section « suite » supprimées. **16/12/2026 : bandeau compact façon Olive & Jet** (demande de Paul : la page doit tenir dans l'écran à l'arrivée) : **grand titre « À propos » masqué** (section `main` désactivée, réactivable), colonne de texte large (0.8 / 1.6 / 0.8), titre ~32 px, texte ~17 px interligne 1.5, photos 24 rem min., marges 20 px. La section « Où sont fabriquées nos chaussettes ? » (Chine) est **masquée** sur cette page (demande de Paul, 15/12/2026) ; l'information reste dans la FAQ (réponse VALIDÉE). Ne jamais écrire ni laisser entendre que les chaussettes sont fabriquées en France. « Originaires des Andes » parle des animaux, pas de l'origine de la fibre (toujours CONDITIONNEL).

### Packs (décision du 30/11/2026)

- **Un seul produit**, 2 options seulement : **Couleur** (noir, gris chiné) et **Taille**. Le stock est suivi par paire (une variante = une couleur + une taille).
- **Pas d'option « Pack »** : elle créerait des stocks séparés sans rapport avec les vraies paires.
- **Mise à jour du 03/12/2026 : les packs passent par l'application Kaching Bundles** (étape 9 de la formation de Paul), qui remplace les remises automatiques Shopify et mon sélecteur :
  - offre « Chaussettes alpaga – Quantity… » : barres 1 / 3 / 6 paires, couleur et taille au choix pour chaque paire, badge **« Recommandé »** sur 3 paires (pas « Le plus populaire » : affirmation non prouvée), livraison offerte appliquée par Kaching sur les packs 3 et 6, compte à rebours **désactivé** (fausse rareté interdite) ;
  - bloc d'application Kaching dans `templates/product.json` (bloc `shopify://apps/kaching-bundles/...`) + intégration Kaching activée **uniquement sur dawn/main** (jamais sur Horizon) ;
  - l'ancien bloc `alpoya_pack_selector` (« Alpoya : packs 1/3/6 ») et le sélecteur de quantité Dawn sont **masqués** (pas supprimés) ;
  - les prix des packs se règlent **dans Kaching**, pas dans le thème. À vérifier quand le prix final sera fixé : Kaching affichait 33,99 € pour 1 paire au lieu de 34,90 €.
- Les liens de la page d'accueil `?pack=1|3|6` mènent simplement à la fiche produit.
- Livraison offerte dès 3 paires : appliquée par Kaching sur les packs ; réglage d'expédition Shopify à faire par Paul pour les paniers composés autrement.

### En-tête et menu

- Barre d'annonce vert forêt : « Livraison offerte dès 3 paires » · « Retours simples en France » (CONDITIONNEL) · « Satisfait ou remboursé [X] jours ».
- Menu principal (`main-menu`) : ~~Chaussettes · Idées cadeaux · Notre matière · Guide des tailles~~ → **remplacé le 04/12/2026 par Accueil · Chaussettes · À propos · Contact** (voir §6 bis).
- Logo, recherche, compte, panier. Mobile : logo centré, menu burger.

### Page d'accueil (ordre)

1. Barre d'annonce · 2. En-tête · 3. Bannière principale (texte à gauche, photo à droite ; image propre au mobile) · 4. Bandeau **3** bénéfices avec pictogrammes (décision du 04/12/2026, voir §6 bis) · 5. Packs 1 / 3 « Recommandé » / 6 avec prix par paire · 6. Comparatif coton / laine / alpaga (qualitatif, aucun chiffre) · 7. Notre matière (composition exacte) · 8. Avis (masqué sans vrais avis) · 9. Guide des tailles (résumé) · 10. Section cadeau (vert forêt) · 11. Garanties et service client · 12. FAQ (4 à 6 questions) · 13. Pied de page (anthracite).

### Fiche produit (ordre)

**Haut de page :** galerie de vraies photos (portées, à plat, motif, épaisseur, emballage) · titre (+ note seulement avec de vrais avis) · prix (TTC ou « TVA non applicable, art. 293 B du CGI » selon le statut, CONDITIONNEL) · 3 bénéfices courts en puces · sélecteur de pack 1 / 3 / 6 avec prix par paire et « Livraison offerte dès 3 paires » · couleur · taille avec la pointure française sur chaque bouton + lien « Guide des tailles (pointure + mollet) » ouvrant une fenêtre · bouton argile « Ajouter au panier » · sous le bouton : délai de livraison réel puis 4 icônes (composition, garantie, retours, livraison offerte).

**Accordéons :** Composition et détails (% exact + explication honnête du mélange de fibres) · Guide des tailles complet · Livraison et retours · Entretien · « Comment composer mon pack ? ».

**Sous la fiche :** Notre matière (court) · Comparatif matières · Bandeau de réassurance · Avis vérifiés (masqué) · FAQ des objections (épaisseur, durée de vie, taille, peau sensible) · Bloc cadeau · **barre « Ajouter au panier » fixe en bas de l'écran sur mobile**.

### Panier

Tiroir latéral · message de progression « Plus que X paire(s) pour la livraison offerte » · sous le bouton de commande : garantie, retours, moyens de paiement (quand les paiements seront actifs) · pas de produits suggérés (plus tard éventuellement : « passer au pack 3 »).

### FAQ

Questions du guideline : Trop fines ? · Durée de vie ? · Lavage ? · Et si la taille ne va pas ?
Ajoutées : Mélanger couleurs et tailles dans un pack ? · Alpaga ou mérinos ? · Comment fonctionne la garantie ? · D'où vient la fibre ? (CONDITIONNEL) · **Où sont-elles fabriquées ?** Réponse VALIDÉE, courte et honnête : « Nos chaussettes sont fabriquées en Chine par notre fournisseur. Leur composition exacte est indiquée sur la fiche produit. »

### Pied de page

Fond anthracite, logo ivoire et signature · colonne Navigation · colonne Aide (contact, suivi de commande) · liens légaux (politiques Shopify) · inscription à la newsletter · identité de l'entreprise et SIRET [À DÉFINIR] · icônes de paiement une fois les paiements activés.

### Mobile et ordinateur

Mobile d'abord : image de bannière propre au mobile, logo centré, accordéons, barre d'achat fixe en bas, tableaux qui défilent dans leur cadre, aucune fenêtre surgissante à l'arrivée. Ordinateur : contenu limité à 1200 px, bannière en 2 colonnes, packs sur 3 colonnes avec le pack 3 encadré en argile.

## 6. Écarts connus entre le thème et le guideline (à corriger plus tard, sur demande)

Relevés le 30/11/2026. **Corrigés le 01/12/2026** (fichier `assets/alpoya.css`, chargé dans `layout/theme.liquid`, + réglages) :

1. ~~Cartes produit en beige~~ → schéma 5 transformé en **Blanc** (fond #FFFFFF) et utilisé pour les cartes produit, collection et blog.
2. ~~Schéma 5 en argile décoratif~~ → corrigé (voir 1). Bouton du formulaire de contact passé en contour vert forêt (03/12/2026). **Reste :** bouton de la page 404 encore en argile.
3. ~~Titres en anthracite~~ → titres en **vert forêt** sur les fonds clairs (schémas 1, 2, 5), couleur du texte sur les fonds sombres (3, 4).
4. ~~Tailles~~ → « Taille du texte » à 115 % (texte courant 17 px mobile / 18 px ordinateur). Titres : H1 34 / 52 px, H2 27 / 34 px. Les titres de section utilisent la taille « h2 » ; seules les bannières principales gardent « h1 ».
5. ~~Lora italique et DM Sans gras~~ → Lora italique chargée pour les sur-titres (`subtitle`). DM Sans gras était déjà chargé par Dawn : boutons et prix en gras, prix ~22 px sur la fiche produit.
6. À créer sur mesure (non natif dans Dawn) : cartes de packs 1/3/6 avec « Recommandé » et prix par paire, tableau comparatif, tableau des tailles, barre « Ajouter au panier » fixe sur mobile.
   - Fait (page d'accueil) : sections `alpoya-packs` (cartes de packs) et `alpoya-tableau` (tableau réutilisable : comparatif, tailles). Réutiliser ces sections plutôt que d'en créer d'autres.
   - Modification de Dawn : `image-with-text` accepte 2 blocs de texte au lieu d'un.
   - Fait (fiche produit) : bloc `alpoya_pack_selector` ajouté à `main-product` (snippet `alpoya-pack-selector`, réglages « Remise dès 3 / 6 paires » en %, 0 = placeholder) et section `alpoya-sticky-atc` (barre d'achat fixe sur mobile).

## 6 bis. État de la boutique Shopify (01/12/2026)

- Produit `chaussettes-en-alpaga` créé (statut Actif ; la boutique reste protégée par mot de passe). Options : **Couleur** (Noir, Gris chiné) et **Taille** (S · 35-38, M · 39-42, L · 43-46).
- **PROVISOIRE, à corriger avant l'ouverture :** tailles et pointures (à confirmer avec le fournisseur), stock de 10 par variante (tests).
- Menu principal : Chaussettes · Idées cadeaux · Notre matière · Guide des tailles.
- Prix affiché au format français « 34,90 € » (format de devise Shopify modifié par Paul + code « EUR » masqué dans le thème).
- **Images IA PROVISOIRES** (fichiers Shopify `couple-canape-provisoire_1.jpg` = couple sur le canapé, bannière d'accueil ; `chaussettes-a-plat-provisoire.jpg` = paire à plat, section « Notre matière » de l'accueil ; aussi utilisées dans les sections cadeau, « Notre matière » de la fiche produit et en bannière des pages Notre matière et Idées cadeaux) : à remplacer par de vraies photos des échantillons avant la publication (guideline §5.2). Paul confirme que le motif est fidèle : losanges noirs pleins sur le gris chiné, losanges gris en contour sur le noir.
- Modèles de page créés : `page.notre-matiere`, `page.guide-des-tailles`, `page.idees-cadeaux`. Le **tableau du guide des tailles est dans le texte de la page Shopify** (modèle : `docs/contenu-pages/guide-des-tailles.html`) : il s'affiche sur la page, dans la fenêtre « Guide des tailles » et dans l'accordéon de la fiche produit.

### 03/12/2026 : prix et fournisseur

- **Prix d'une paire VALIDÉ : 29,90 €** (décision de Paul). Prix des packs VALIDÉS **le 04/12/2026 (remplacent 75,90 € / 134,90 €)**, mêmes remises qu'Olive & Jet (réglés dans Kaching en « Prix fixe », arrondi des prix Kaching **désactivé**) : présentés **« X achetées + Y offertes »** comme Olive & Jet : **3 paires = 2 achetées + 1 offerte = 59,80 €** (soit 19,93 € la paire), **6 paires = 3 achetées + 3 offertes = 89,70 €** (soit 14,95 € la paire). Prix exacts au centime (2 × 29,90 et 3 × 29,90) pour que « offerte » soit vrai ; ne pas les arrondir. Pas de faux prix barré sur « 1 paire » (Olive & Jet affiche 40 € barré → 20 € : exclu). Marge estimée avant publicité ≈ 27 € (pack 3) et ≈ 33 € (pack 6) : marge serrée sur le pack 6 une fois la pub payée. **« 1 paire » est sélectionnée par défaut** dans Kaching ; l'étiquette « Recommandé » reste sur 3 paires. Les cartes de packs du thème (accueil, Idées cadeaux) reprennent ces prix à la main : à mettre à jour si les prix Kaching changent.
- Devis fournisseur retenu (en attente de confirmation de la composition) : livraison France comprise, 1 paire 9,90 $, 3 paires 24,10 $, puis 7,10 $ par paire supplémentaire (6 paires ≈ 45,40 $). Délai annoncé **8 à 13 jours**. Couleurs : gris foncé et noir. Matière annoncée « Alpaca wool » **sans pourcentage** : la composition exacte reste [À DÉFINIR] et doit être confirmée par écrit avant d'affirmer quoi que ce soit.

### 03/12/2026 : pages obligatoires (étape 10)

- Textes des politiques rédigés dans `docs/contenu-pages/politiques/` (mentions légales, CGV, livraison, retours et remboursements, confidentialité), avec placeholders. Paul les colle dans Shopify › Paramètres › Politiques. Ce sont des modèles, pas un avis juridique : à faire relire (comptable, CCI ou juriste) avant l'ouverture.
- Les politiques s'affichent automatiquement dans le pied de page (réglage « Afficher les liens vers les politiques »). Adresses Shopify : `/policies/terms-of-sale` (CGV, case Shopify « Conditions de vente »), `/policies/legal-notice`, `/policies/shipping-policy`, `/policies/refund-policy`, `/policies/privacy-policy`.
- Page Contact : modèle `page.contact` traduit (texte d'accueil + formulaire), adresse `/pages/contact`.
- Point de vigilance RGPD : si le fournisseur chinois expédie directement, le nom et l'adresse des clients sont transférés hors UE ; c'est indiqué (à compléter) dans la politique de confidentialité.

### 04/12/2026 : menu et formes (demandes de Paul, inspirées d'Olive & Jet)

- **Menu principal VALIDÉ (remplace celui du 30/11) :** Accueil · Chaussettes · À propos · Contact. Idées cadeaux, Notre matière et Guide des tailles restent accessibles par le pied de page (menu « Navigation » : À propos, Chaussettes, Idées cadeaux, Notre matière ; menu « Aide » : Contact, Guide des tailles) et par la fiche produit.
- Pas d'entrée « Avis » tant qu'il n'y a pas de vrais avis. Paul a demandé des avis « comme les autres » : refusé (faux avis interdits) ; la section avis reste masquée.
- **Coins arrondis :** boutons et champs 12 px ; cartes, encadrés, photos et fenêtres 16 px (réglages du thème) ; sections Alpoya arrondies dans `assets/alpoya.css` (§6).
- **Cartes de packs retirées de la page d'accueil** (section `packs` masquée, réactivable dans l'éditeur) : les packs se choisissent sur la fiche produit (Kaching). Elles restent sur la page Idées cadeaux.
- **Tableau comparatif façon Olive & Jet** (accueil, fiche produit, page Notre matière) : section `alpoya-tableau` en style « comparatif » : sur-titre « Comparez », colonne « Alpaga » en premier, en vert forêt avec coches, Coton et Laine classique en gris **sans croix** (une croix sur une qualité réelle serait trompeuse), garantie sous la colonne Alpoya. Tient dans l'écran sur mobile. Version plus discrète (carte max. 76rem, texte 14 px, titre réduit) demandée le 04/12/2026.
- **Section « Trouvez votre taille » retirée de la page d'accueil** (section `tailles` masquée, réactivable) : le guide reste sur la fiche produit (fenêtre + accordéon) et sur la page Guide des tailles.
- **Section « Notre matière » retirée de la page d'accueil** (15/12/2026, décision de Paul ; section `matiere` masquée, réactivable) : elle montrait les anciennes chaussettes. La matière reste expliquée sur la fiche produit et la page Notre matière.
- **Section cadeau (vert forêt) retirée de la page d'accueil** (section `cadeau` masquée, réactivable) : elle reste sur la fiche produit et la page Idées cadeaux.
- **Bandeau des bénéfices de l'accueil : 3 bénéfices, plus de pourcentage** (décision de Paul) : « Chaud sans l'épaisseur » (thermomètre), « Respirant » (circulation de l'air ; titre changé le 04/12/2026, à la place de « Pieds au sec » ; « antitranspirant » écarté car promesse fausse : une chaussette n'empêche pas de transpirer), « Ne gratte pas » (plume). Pictogrammes SVG en trait fin, vert forêt #263E34, 40 px ordinateur / 32 px mobile, centrés, 3 colonnes sur ordinateur, 1 colonne sur mobile (`assets/alpoya.css` §7, ciblant la section `benefices` ; les pictogrammes suivent l'**ordre** des colonnes). **Ne jamais remettre le bloc « [X] % d'alpaga » sur la page d'accueil** : comme chez Olive & Jet, la composition exacte se donne uniquement sur la fiche produit, dans la rubrique déroulante de composition (actuellement « Composition et détails », + « Entretien » séparé), et seulement après confirmation écrite du fournisseur.
- **Guide des tailles (04/12/2026, Paul : « fais au mieux »)** : on garde le **lien « Guide des tailles » sous les tailles** (texte raccourci le 18/12/2026 à la demande de Paul, « (pointure + mollet) » retiré) de la fiche produit (fenêtre) et la page Guide des tailles (pied de page, menu Aide). La rubrique déroulante « Guide des tailles » de la fiche, qui faisait doublon avec la fenêtre, est **masquée** (réactivable). Ne pas retirer le lien sous les tailles : la taille est la première objection des acheteurs (guideline §2).
- **Bandeau de réassurance compact sur l'accueil** (remplace la section « Achetez l'esprit tranquille », clé de section `reassurance`) : 3 éléments sur fond beige, pictogramme vert forêt à gauche du titre (`assets/alpoya.css` §8, ordre : camion, flèche retour, bulle) : « Livraison offerte dès 3 paires », « Satisfait ou remboursé [X] jours », « Une question ? On vous répond » + lien Contact. Les détails (rétractation 14 jours, délais) restent dans les politiques et sur la fiche produit.
- **Bannière principale allégée (04/12/2026, demande de Paul)** : bloc sous le bouton supprimé (lien « Offrir une paire → », ligne de preuves « % d'alpaga · satisfait ou remboursé · retours », mention « image provisoire »). Ne pas le remettre ; les preuves sont dans le bandeau de réassurance. L'image de la bannière reste une image IA provisoire (voir §6 bis).
- **Bouton de la bannière principale : « Découvrir »** (08/12/2026, demande de Paul, remplace « Je réchauffe mes pieds » sur l'accueil uniquement).
- **Barre d'annonce en défilement automatique** (08/12/2026, demande de Paul) : réglage Dawn « rotation automatique », un message toutes les 5 secondes, flèches conservées.
- **Garantie « Satisfait ou remboursé » VALIDÉE : 30 jours** (08/12/2026, décision de Paul). Remplace tous les « [X] jours » du thème et des politiques ; conditions précises (état, frais de retour) encore [À DÉFINIR]. **Paul doit la tenir** : garantie annoncée = engagement (guideline §2).
- **Barre d'annonce (08/12/2026)** : 3 messages qui défilent : « 2 achetées + 1 offerte » · « Livraison gratuite dès 3 paires » · « Satisfait ou remboursé 30 jours ». « Retours simples en France » retiré (pas d'adresse de retour en France). Refusés : « 2 achetées 2 offertes » (ne correspond à aucun pack) et « Livraison gratuite » sans condition (fausse en dessous de 3 paires).
- **Logos de paiement (trust badges, 08/12/2026)** : activés dans le pied de page et sous « Ajouter au panier » (bloc `paiement` de la fiche produit, styles `assets/alpoya.css` §9). Ils n'affichent **que les moyens de paiement réellement activés** dans Shopify (`shop.enabled_payment_types`) : invisibles tant que les paiements ne sont pas activés. Jamais de faux badges (« 100 % sécurisé », SSL, logos non acceptés).
- Page « Bientôt ouvert » (mot de passe) traduite, décor argile retiré. Mention « propulsé par Shopify » retirée du pied de page.

### 15/12/2026 : Dawn publié

- **Paul a publié le thème `dawn/main`** (Horizon est passé en brouillon). La boutique reste **privée** (mot de passe). Règle maintenant : ne pas modifier Horizon, ne jamais lever le mot de passe.
- Modèles de page **reliés par Paul** dans Shopify : `a-propos`, `notre-matiere`, `idees-cadeaux`, `guide-des-tailles`. Menu : faute « Acceuil » corrigée en « Accueil ».
- **Attention :** les placeholders `[À DÉFINIR : ...]` sont désormais sur le thème publié. Tant que la boutique est sous mot de passe, c'est acceptable ; **avant de lever le mot de passe, il ne doit plus en rester aucun** (les remplir ou masquer les blocs concernés).

### 15/12/2026 : nouveau modèle de chaussettes et bannière

- **Paul a changé de modèle de chaussettes** : les anciennes (noir / gris chiné, double losange) ne sont pas validées. Nouveau modèle d'après l'image fournie : **crème, chevrons sur la jambe, talon et pointe gris**. Couleurs, nom des variantes, composition et tailles du nouveau modèle : **[À DÉFINIR]**. Les textes du site qui citent « noir / gris chiné » sont à mettre à jour quand Paul confirme les couleurs.
- **Bannière d'accueil façon Olive & Jet** : section `banniere` (`image-banner` de Dawn), image sur toute la largeur, texte à gauche sur l'image (schéma 3, voile 30 % (réglage par pas de 10)), texte sous l'image sur mobile. Image : ~~`Chaussettes_en_laine_au_coucher_du_soleil.png`~~ → **`banniere-chaussettes-creme_1.jpg`** depuis le 16/12/2026 (fichier Shopify ; alpagas dans un pré, chaussettes crème posées sur un banc : Paul confirme que les traits de la jambe sont justes sur cette image, ils étaient faux sur l'ancienne), **image IA provisoire** à remplacer par une vraie photo du nouveau modèle avant l'ouverture. Paul a choisi ce décor de montagne pour l'accueil (exception à la règle « montagne uniquement dans Notre matière »). L'ancienne bannière `hero` est masquée (réactivable). **16/12/2026 : bannière moins haute, façon Olive & Jet** (demande de Paul) : hauteur Dawn « petite » (au lieu de « adapter à l'image »), hauteur environ 40 % de la largeur de l'écran sur ordinateur, cadrage réglé pour voir **la tête de l'alpaga et les chaussettes en entier** (`assets/alpoya.css` §13 ; premier essai refusé par Paul : tête de l'alpaga coupée).

### 15/12/2026 : nouveaux prix (décision de Paul)

- **1 paire 24,90 € · 3 paires 49,90 € · 6 paires 79,90 €** (remplacent 29,90 / 59,80 / 89,70). Prix réglés dans Shopify (18 variantes) et dans Kaching (« Prix fixe »).
- 49,90 € ≠ 2 × 24,90 € et 79,90 € ≠ 3 × 24,90 € : les mentions « 2 achetées + 1 offerte » / « 3 achetées + 3 offertes » ne sont **plus vraies** et ont été retirées (barre d'annonce : « -33 % dès 3 paires », exact : 49,90 au lieu de 74,70 € ; cartes de packs : prix par paire 16,63 € et 13,32 €). Ne pas les remettre sans prix exacts.

### 15/12/2026 : nouvelle FAQ de la page d'accueil (demande de Paul, inspirée d'Olive & Jet)

- Section `faq` de l'accueil (`collapsible-content` de Dawn) : titre centré « Vous avez des questions ? Nous avons les réponses. », fond ivoire, questions en DM Sans gras vert forêt, symboles + / − (style dans `assets/alpoya.css` §10), toutes fermées par défaut. Chaque question est un bloc modifiable dans l'éditeur.
- 7 questions écrites par Paul : qui est derrière Alpoya et où sont fabriquées les chaussettes (Chine, dit clairement) · d'où provient la laine d'alpaga · à qui s'adressent les chaussettes · mélanger tailles et couleurs dans les packs · qualités de la fibre · porter toute l'année · retours. Elles remplacent l'ancienne FAQ de l'accueil (trop fines, durée, lavage, taille, mélange, fabrication). Les FAQ des autres pages ne changent pas.
- **Question « D'où provient notre laine d'alpaga ? » (Andes) : bloc MASQUÉ** (`disabled`) tant que le fournisseur n'a pas confirmé par écrit l'origine de la fibre (CONDITIONNEL). Paul l'affiche dans l'éditeur une fois la confirmation reçue.
- **À confirmer avant l'ouverture** : origine exacte de la fibre, fonctionnement des packs (réduction Kaching sur couleurs et tailles mélangées), conditions de retour et d'échange (politique de retour).

### 15/12/2026 : pied de page compact (demande de Paul, inspiré d'Olive & Jet sans le copier)

- **Fond vert forêt** (schéma 3) et texte ivoire, à la demande de Paul (remplace le fond anthracite prévu au §5 bis).
- **Montagnes originales** dessinées en SVG au-dessus du pied de page (`sections/footer.liquid`) : chaîne beige alpaga au fond, vert forêt devant, petites neiges ivoire. Couleurs Alpoya uniquement.
- Colonnes alignées sur une ligne sur ordinateur (logo, slogan en Lora italique, Navigation, Aide, entreprise, newsletter) ; une colonne centrée sur mobile ; espaces réduits (`assets/alpoya.css` §11).
- **Liens « Idées cadeaux », « Notre matière » et « Guide des tailles » masqués dans le pied de page** par le thème (liste dans `sections/footer.liquid`), même s'ils restent dans les menus Shopify « Navigation » et « Aide ». Les pages existent toujours (accessibles depuis la fiche produit). Pour les remettre : retirer l'adresse de la liste.
- Logos de paiement : icônes natives Shopify en couleur, **uniquement les moyens réellement activés** (`shop.enabled_payment_types`) ; rien ne s'affiche tant que les paiements ne sont pas activés.

### 15/12/2026 : anciennes photos retirées de la fiche produit

- Sections « Notre matière » (`matiere`, paire noir / gris à plat) et cadeau (`cadeau`, couple sur le canapé avec les anciennes chaussettes) **masquées sur la fiche produit** (réactivables dans l'éditeur) : elles montraient l'ancien modèle. À remettre avec de vraies photos du nouveau modèle.

### 16/12/2026 : section d'avis (mur de cartes façon Olive & Jet)

- Nouvelle section `alpoya-avis` (fournie par Paul dans un ZIP, adaptée aux couleurs et polices Alpoya) : cartes décalées, 3 colonnes ordinateur, 2 tablette, 1 mobile par défaut (réglable), étoiles argile, avatar beige. Placée sur l'accueil à la place de l'ancienne section `avis` (texte « [AVIS À VENIR] »).
- **Aucun avis renseigné** : la section n'affiche rien sur la boutique tant que Paul n'a pas ajouté de vrais avis dans l'éditeur (bloc « Avis authentique »). Les 11 textes de la maquette (en partie ceux d'Olive & Jet) **n'ont pas été repris**.
- Note, date, « achat vérifié » et photo client : seulement si c'est vrai et autorisé.
- **Les 2 photos du ZIP (bleu marine sur canapé, écru avec chaussure de marche) ne sont PAS intégrées** : elles ressemblent à des photos de clients d'Olive & Jet. À n'ajouter que si Paul confirme qu'elles sont à lui ou à un client Alpoya qui a donné son accord.
- **16/12/2026 : 4 avis de testeurs ajoutés** (Thomas L., Laura B., Camille R., Maxime D.), textes fournis par Paul, qui confirme que ce sont de vraies personnes ayant testé le modèle crème. Titre de la section : « Ce qu'en disent nos testeurs » (pas « clients » : aucune commande). **Sans note en étoiles, sans date, sans « Achat vérifié »** (rien de tout cela n'a été fourni ni n'existe). Ne pas les présenter comme des avis d'acheteurs.
- **16/12/2026 : 2 avis de testeurs de plus** (Antoine G., Manon P.), même règle (vraies personnes selon Paul, sans note, date ni « Achat vérifié »). 6 avis : 3 colonnes sur ordinateur. **Photos (mise à jour)** : Paul confirme que les 2 photos (écru avec chaussure de marche pour Antoine G., bleu marine sur canapé pour Maxime D.) ont été prises par ces testeurs avec des chaussettes qu'il vend. Elles sont recadrées (bandes noires retirées) et ajoutées par Paul dans l'éditeur (fichiers Shopify `avis-antoine-g.jpg`, `avis-maxime-d.jpg`). Si le bleu marine n'est pas proposé à la vente, retirer la photo de Maxime. Notes réglées par Paul dans l'éditeur (5 étoiles, 4 pour Manon P.) : données par les testeurs selon Paul.
- **16/12/2026 : 2 derniers avis de testeurs** (Élodie R., Lucas M.), vraies personnes selon Paul. Premier texte d'Élodie refusé (« J'ai hésité avant de commander… valent leur prix » : faux, elle n'a pas acheté) ; Paul a fourni un texte corrigé. Ajoutés **sans note** (0) en attendant celle des testeurs. 8 avis = 4 rangées de 2.
- **16/12/2026 : disposition finale des avis** (demande de Paul, après plusieurs essais refusés : colonnes décalées, rangées avec trous, cartes étirées vides) : **grille régulière de 2 colonnes** sur ordinateur (1 sur mobile), cartes de même hauteur par rangée, texte centré verticalement. **Carte avec photo = petite photo à gauche** (13 rem de large sur ordinateur, 11 rem sur mobile, cadrée pour voir les chaussettes ; réduite à la demande de Paul pour que toutes les rangées soient fines comme Laura / Camille) **et texte à droite.** Ordre : Thomas · Antoine (photo) / Laura · Camille / Maxime (photo) · Manon (photos en diagonale).
- **16/12/2026 : avis plus compacts** (demande de Paul : « trop grands ») : grille en rangées régulières (au lieu de colonnes décalées), contenu limité à 960 px, photos carrées (cadrage centré un peu vers le haut, pour voir les chaussettes en entier ; recadrage plus serré refusé par Paul : on ne voyait pas bien les chaussettes), texte des avis 15 px, étoiles et avatars réduits. **17/12/2026 : encore un peu plus petits** (demande de Paul) : contenu limité à ~990 px (86 rem), photos 11 rem de large sur ordinateur / 10 rem sur mobile, marges intérieures et espaces entre cartes réduits, avatars 2,6 rem ; taille du texte inchangée (lisibilité).

### 16/12/2026 : fiche produit plus compacte (demande de Paul : « trop énorme », référence Olive & Jet)

- Réglage « Taille du média » : **petite** (photo 45 % de la largeur au lieu de 55 %, comme Olive & Jet), marge du haut 36 → 20 px.
- Titre du produit **~38 px sur ordinateur, ~30 px sur mobile** (au lieu de ~52 / 34 px) pour tenir sur une ligne ; espaces entre les éléments de la colonne d'infos 15 → 12 px (`assets/alpoya.css` §12).
- 3 puces de la fiche produit : « Chaud sans l'épaisseur » · **« Respirant, pour des pieds plus à l'aise »** (remplace « Pieds au sec, les odeurs aussi s'en vont » : promesse sur les odeurs non prouvée) · « Ne gratte pas ». La même phrase sur les odeurs reste sur la page Notre matière (à corriger si Paul le demande).

## 7. Informations encore manquantes (placeholders)

Prix (unitaire et packs) · composition exacte (% alpaga) · origine de la fibre · épaisseur et renforts · tailles, pointures, tour de mollet · entretien · délais de livraison · adresse de retour (conditionne « Retours simples en France ») · couleurs supplémentaires · avis clients (masquer le bloc tant qu'il n'y en a pas) · e-mail et délai de réponse du service client · photos produit · SIRET, mention TVA, médiateur de la consommation, moyens de paiement, zones et frais de livraison (1-2 paires), adresse de l'entreprise.

Le détail (page d'accueil en 13 sections §7.2, fiche produit §7.3, pages légales §7.4, ton et textes validés §8, bonnes pratiques mobile §9) est dans le guideline.

### 16/12/2026 : relecture des textes visibles (validée par Paul : « fais tout »)

- ~~« Six coloris » retirés~~ **erreur corrigée le même jour** : le nouveau modèle existe en **6 couleurs VALIDÉES (dans Shopify) : beige écru, bordeaux, gris anthracite, marron, bleu marine, rose** ; tailles S · 35-38, M · 39-42, L · 43-46. « Six coloris » / « 6 couleurs » remis, mélange des couleurs dans les packs remis, liste des couleurs dans « Composition et détails ». Les anciennes couleurs noir / gris chiné n'existent plus.
- Fiche produit : description du modèle mise à jour (« motif chevrons sur la jambe, talon et pointe gris ») ; « Comment composer mon pack ? » ne cite plus noir / gris chiné.
- Tableau comparatif (accueil et fiche produit) : ligne « Odeurs » supprimée (promesse non prouvée) ; « Pieds au sec » → « Respirant ».
- Bénéfice « Respirant » de l'accueil : « restent plus au sec » (au lieu de « au sec toute la journée »). FAQ fiche produit : « L'alpaga est bien plus doux que la laine classique » (au lieu de « ne gratte pas »).
- Barre d'annonce : « Livraison **offerte** dès 3 paires » (même mot partout sur le site).
- FAQ de l'accueil « À qui s'adressent… » : personnes frileuses en premier, ajout « Ceux qui veulent faire plaisir » (cadeau), randonneurs après (cible 45-80 ans).

### 17/12/2026 : 2 avis de testeurs de plus

- **Chloé M.** (photo : chaussette rose sur parquet, prise par elle selon Paul ; fichier recadré `avis-chloe-m.jpg`, à ajouter par Paul dans l'éditeur) et **Mathis B.**, vraies personnes selon Paul. Ajoutés **sans note** (0) en attendant celle des testeurs. 10 avis = 5 rangées de 2 ; Chloé (photo) à gauche de la 5e rangée, en diagonale de Lucas.
- **17/12/2026 : toutes les cartes d'avis ont la même hauteur sur ordinateur** (demande de Paul : « que tous les avis aient la même taille ») : `grid-auto-rows: 1fr`, texte centré verticalement. Sur mobile (1 colonne), chaque carte garde sa hauteur naturelle.

### 17/12/2026 : bandeau des bénéfices de l'accueil (textes de Paul)

- « Respirant » : « L'air circule, vos pieds restent au sec. » · « Ne gratte pas » : « Une fibre douce et agréable au contact de la peau. » Pas d'émoji plume ajouté : le pictogramme plume en trait fin est déjà là (pas d'émojis, guideline).

### 18/12/2026 : tableau comparatif (accueil et fiche produit)

- Ligne « Humidité » renommée **« Aération »** ; laine classique : « Correct » → « Moyenne » → **« Respirabilité modérée »** (demandes de Paul).
- **« Antitranspirant » refusé à nouveau** (demandé par Paul à la place de « Respirant ») : promesse fausse, une chaussette n'empêche pas de transpirer. Paul a choisi à la place « Garde les pieds au sec », puis **« Thermorégulant »** (colonne Alpaga, ligne Aération, 18/12/2026).
- Coton, ligne Aération : « Garde la transpiration » → **« Retient l'humidité »** (demande de Paul).

### 18/12/2026 : livraison offerte sur toutes les commandes (décision de Paul)

- Paul confirme que **la livraison est offerte dès 1 paire**. « Livraison offerte dès 3 paires » devient **« Livraison offerte »** partout dans le thème (barre d'annonce, bandeau de réassurance de l'accueil, fiche produit : icône, garanties, « Livraison et retours », « Comment composer mon pack ? », pied des cartes de packs). Paul doit régler l'expédition à 0 € dans Shopify et mettre à jour sa politique de livraison.
- **Délai de livraison VALIDÉ : 8 à 12 jours ouvrés** (décision de Paul, 18/12/2026 ; fournisseur annonçait 8 à 13). Réglé par Paul dans Shopify (Marchés › France › Standard : 0 €, 8 à 12 jours) et écrit sur la fiche produit (texte sous le bouton, « Livraison et retours », garanties). Politique de livraison et CGV (`docs/contenu-pages/politiques/`) mises à jour (livraison offerte dès 1 paire, 8 à 12 jours, prix 24,90 / 49,90 / 79,90) : **Paul doit les recoller dans Shopify › Paramètres › Politiques**.
- **Express France désactivé par Paul** (18/12/2026 ; « 1 à 2 jours » impossible à tenir). Standard France vérifié : « Gratuit · 8 à 12 jours ouvrables ». Express désactivé aussi dans les autres pays (Allemagne, Belgique, Espagne, Italie…) : il ne reste que « Standard international » (prix et délai à vérifier par Paul). Les autres pays (Allemagne, Belgique, Espagne, Italie…) gardent des frais : « Livraison offerte » du site vise la France.
- **18/12/2026 : Paul a recollé dans Shopify** la politique d'expédition (livraison offerte dès 1 paire, 8 à 12 jours) et les CGV (6 couleurs, prix 24,90 / 49,90 / 79,90, livraison offerte, 8 à 12 jours). Reste : politique « Coordonnées » (obligatoire, vide) à remplir avec les infos de Paul.

### 18/12/2026 : fiche produit allégée (demande de Paul)

- Lien sous les tailles : « Guide des tailles » (sans « (pointure + mollet) »).
- **Les 4 icônes sous « Ajouter au panier »** (% d'alpaga, satisfait ou remboursé 30 jours, retours, livraison offerte ; blocs `reassurance-1` et `reassurance-2`) **masquées** (réactivables dans l'éditeur). La phrase « Livraison offerte, en 8 à 12 jours ouvrés » reste sous le bouton.
- Boutons de couleur et de taille (choix sélectionné et survol) en **vert forêt #263E34** au lieu de noir (`assets/alpoya.css` §14). Les étiquettes noires de Kaching (« ÉCONOMISEZ … », « Meilleure offre ») se changent dans Kaching (réglages de design), pas dans le thème.

### 18/12/2026 : pack 3 paires à 49,80 € et « 2 achetées + 1 offerte »

- Pack 3 paires passé par Paul de 49,90 € à **49,80 €** dans Kaching (= 2 × 24,90 €), pour que « 2 achetées + 1 offerte » soit vrai. Barre d'annonce : « -33 % dès 3 paires » → **« 2 achetées + 1 offerte »**. Paul ne veut que ce changement : les cartes de packs du thème (49,90 €) et le modèle de CGV dans `docs/` n'ont pas été modifiés (ne pas les changer sans demande).
- Le pack 6 paires (79,90 €) affiche toujours « 3 achetées = 3 offertes » dans Kaching : **faux** (3 × 24,90 = 74,70 €). À corriger : texte « 6 paires » ou prix 74,70 €.
- Badges Kaching (« ÉCONOMISEZ … », « Meilleure offre ») : « Fond du badge » réglé par Paul en #263E34 dans les couleurs de marque Kaching.
- Rubrique « Comment composer mon pack ? » de la fiche produit (`tab-pack`) **masquée** (18/12/2026, demande de Paul : « supprimer »). Le titre Kaching « Composez votre pack » est à effacer par Paul dans Kaching.

### 18/12/2026 : e-mail du service client

- **E-mail VALIDÉ : contact@alpoya.fr** (décision de Paul), affiché avec lien sur la page Contact et dans « Une question ? » de la fiche produit. Le délai de réponse reste [À DÉFINIR]. Les modèles de politiques (`docs/`) n'ont pas été modifiés. La redirection vers la boîte personnelle de Paul se règle dans Shopify › Paramètres › Domaines (transfert d'e-mails), pas dans le thème.
- Bouton « Ajouter au panier » **centré** dans la colonne de la fiche produit (`assets/alpoya.css` §15, demande de Paul).
- **Avis des testeurs aussi sur la fiche produit** (18/12/2026, demande de Paul) : copie de la section `avis` de l'accueil (`alpoya-avis`) ajoutée dans `templates/product.json` sous la clé `avis-testeurs`, avant la FAQ. Les deux copies sont indépendantes : un avis ajouté ou modifié dans l'éditeur doit l'être sur les deux pages.

### 25/12/2026 : carrousel photos « Pour tous vos moments » (demande de Paul, disposition inspirée de Stepprs)

- Section `alpoya-moments` (clé `moments`) sur l'accueil (après le comparatif) et la fiche produit (après les garanties) : 5 photos verticales avec étiquette vert forêt (Au jardin · Longues journées · Course à pied · À la maison · Randonnée), défilement automatique toutes les 4 s (pause au survol / toucher), points de navigation. Styles : `assets/alpoya-moments.css`.
- **Étiquettes sous les photos masquées** (25/12/2026, demande de Paul) : réglage de section « Afficher les étiquettes sous les photos » décoché sur les deux pages (réactivable).
- **6e photo ajoutée à la fin** (25/12/2026, demande de Paul) : cycliste en chaussettes marron (`assets/alpoya-moment-velo.webp`, étiquette « À vélo », image IA provisoire), sur les deux pages.
- Photos fournies par Paul : **images IA PROVISOIRES** (fichiers du thème `assets/alpoya-moment-*.webp`), à remplacer par de vraies photos avant l'ouverture (bloc « Photo » dans l'éditeur). Les deux copies (accueil, fiche produit) sont indépendantes.

### 25/12/2026 : même FAQ sur la fiche produit que sur l'accueil

- La FAQ du bas de la fiche produit (ancienne : trop fines, durée, taille, peau) est **remplacée par une copie exacte de la FAQ de l'accueil** (section `faq` : titre, 7 questions, « D'où provient notre laine d'alpaga ? » toujours masquée). Demande de Paul. Les deux copies sont indépendantes : une question modifiée dans l'éditeur doit l'être sur les deux pages.
