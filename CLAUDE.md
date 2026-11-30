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

## 6. Écarts connus entre le thème et le guideline (à corriger plus tard, sur demande)

Relevés le 30/11/2026, **non corrigés** :

1. Cartes produit en beige (schéma 2) alors que le guideline les veut blanches.
2. Tous les boutons principaux des schémas de couleurs sont en argile, y compris les boutons hors achat ; le schéma 5 utilise l'argile en fond décoratif.
3. Titres : Dawn utilise la même couleur pour le texte et les titres ; des titres en vert forêt demandent une règle CSS.
4. Tailles : texte courant à 15 px (mobile) / 16 px (ordinateur) avec `body_scale` 100 % (< 17 px). H2 ordinateur et H1 mobile à 40 px, au-dessus des tailles visées, et le réglage ne descend pas sous 100 %.
5. Lora italique et DM Sans gras ne sont pas chargées par Dawn : ajout de code nécessaire.
6. À créer sur mesure (non natif dans Dawn) : cartes de packs 1/3/6 avec « Recommandé » et prix par paire, tableau comparatif, tableau des tailles, barre « Ajouter au panier » fixe sur mobile.

## 7. Informations encore manquantes (placeholders)

Prix (unitaire et packs) · composition exacte (% alpaga) · origine de la fibre · épaisseur et renforts · tailles, pointures, tour de mollet · entretien · durée de la garantie · délais de livraison · adresse de retour (conditionne « Retours simples en France ») · couleurs supplémentaires · avis clients (masquer le bloc tant qu'il n'y en a pas) · e-mail et délai de réponse du service client · photos produit · SIRET, mentions légales, CGV, mention TVA.

Le détail (page d'accueil en 13 sections §7.2, fiche produit §7.3, pages légales §7.4, ton et textes validés §8, bonnes pratiques mobile §9) est dans le guideline.
