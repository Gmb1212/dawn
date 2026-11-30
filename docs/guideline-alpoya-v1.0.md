<!--
Version texte (Markdown) du guideline Alpoya v1.0, convertie depuis le fichier Word d'origine :
docs/Alpoya_Guideline_Shopify_Claude_Code_v1.0.docx
Le contenu est repris intégralement, sans modification. Seule la ligne d'aide sur le sommaire Word a été retirée.
En cas de doute, le fichier Word fait foi. Les décisions prises après cette version sont dans CLAUDE.md.
-->

**ALPOYA**

*Le confort, naturellement.*

**Guideline de création du site e-commerce sur Shopify**

Document de référence destiné à Claude Code

| **Information** | **Valeur**                                                                                                                                                                                                                |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Version         | 1.0, 30 novembre 2026                                                                                                                                                                                                     |
| Rédigé pour     | Paul Fontaine, fondateur d'Alpoya (débutant en e-commerce)                                                                                                                                                                |
| Sources         | Synthèse concurrentielle (marché France) et analyses Olive & Jet, Hollow Socks, SuriSocks, Summit Alpaca Socks ; décisions validées en conversation (planche d'identité V3, configuration Shopify, GitHub et Claude Code) |
| Boutique        | Shopify, domaine principal alpoya.fr, boutique protégée par mot de passe                                                                                                                                                  |
| Thème           | Dawn, relié au dépôt GitHub Gmb1212/dawn (branche main), en brouillon                                                                                                                                                     |

# 0. Règles d'utilisation pour Claude Code

Ce document est la source de vérité pour construire le site Alpoya. Chaque information porte un statut. Respecte-le strictement.

| **Statut**       | **Signification**                                      | **Ce que tu dois faire**                                                                         |
|------------------|--------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| **VALIDÉ**       | Décision prise par Paul.                               | Appliquer tel quel. Ne pas modifier sans demande explicite.                                      |
| **À DÉFINIR**    | Information manquante (prix, composition, délais…).    | Ne jamais inventer. Mettre un placeholder visible : \[À DÉFINIR : …\].                           |
| **CONDITIONNEL** | Élément validé seulement si un fait est confirmé.      | Afficher uniquement quand Paul confirme le fait ; sinon le masquer ou le laisser en placeholder. |
| **PROPOSITION**  | Recommandation issue des analyses, pas encore validée. | Peut être implémentée, mais la signaler à Paul pour validation.                                  |

## 0.1 Règles absolues

- **Ne jamais inventer** de prix, de pourcentage d'alpaga, de délai, de note, de nombre d'avis, de témoignage, de chiffre de performance ou d'origine. Utiliser un placeholder.

- **Honnêteté commerciale :** les chaussettes sont fabriquées en Chine par un fournisseur. Ne jamais écrire ni suggérer « fabriqué en France », « marque française » ambigu, ni placer un drapeau français à côté du produit. Le droit français sanctionne les pratiques commerciales trompeuses.

- **Tout le site est en français**, vouvoiement. Remplacer le contenu de démonstration anglais de Dawn (« Welcome to our store », « Browse our latest products », « Shop all », etc.).

- **Paul est débutant :** expliquer chaque modification en français simple, sans jargon, à la fin de chaque tâche.

## 0.2 Environnement technique (VALIDÉ)

| **Élément**        | **État actuel**                                                                                                                                                      |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Plateforme         | Shopify                                                                                                                                                              |
| Domaine            | alpoya.fr, défini comme domaine principal (vérification ICANN faite le 30/11/2026). Sous-domaines créés : www.alpoya.fr, account.alpoya.fr.                          |
| Nom de la boutique | Alpoya (Paramètres \> Général)                                                                                                                                       |
| Thème de travail   | Dawn, nommé « dawn/main » dans Shopify, statut Brouillon (non publié). Le thème publié est encore Horizon (thème par défaut, à ne pas modifier).                     |
| Dépôt GitHub       | Gmb1212/dawn (fork de Shopify/dawn), branche main synchronisée avec le thème dawn/main.                                                                              |
| Déjà appliqué      | Couleurs et polices Alpoya dans config/settings_data.json (pull request n°1, fusionnée). Logo horizontal (largeur 180 px) et favicon importés via l'éditeur Shopify. |
| Accès public       | Boutique protégée par mot de passe. Paiements non activés (SIRET en attente).                                                                                        |

## 0.3 Méthode de travail

1.  Travailler sur une branche, puis ouvrir une pull request vers main. Paul fusionne lui-même (« Merge ») : Shopify se met à jour automatiquement.

2.  Une seule modification cohérente par pull request, avec un titre clair en français.

3.  Ne pas dupliquer le thème dans Shopify : une copie perd le lien avec GitHub.

4.  Ne jamais publier le thème ni lever le mot de passe de la boutique : c'est Paul qui le décide.

5.  Les modifications faites par Paul dans l'éditeur Shopify sont renvoyées automatiquement sur la branche main : toujours partir de la dernière version de main.

6.  Préférer les réglages et sections natives de Dawn ; créer une section sur mesure seulement quand Dawn ne permet pas le rendu demandé.

7.  Ne toucher ni aux paiements, ni aux taxes, ni aux réglages du compte Shopify.

# 1. Identité et positionnement de la marque

| **Élément**   | **Décision**                                                                                                               | **Statut** |
|---------------|----------------------------------------------------------------------------------------------------------------------------|------------|
| Nom de marque | Alpoya (aucun résultat à l'INPI, recherche du 30/11/2026)                                                                  | **VALIDÉ** |
| Signature     | « Le confort, naturellement. » Utilisée comme signature (logo, pied de page), pas comme titre principal.                   | **VALIDÉ** |
| Domaine       | alpoya.fr                                                                                                                  | **VALIDÉ** |
| Marché        | France, en français                                                                                                        | **VALIDÉ** |
| Produit       | Chaussettes en alpaga (format crew). Produit de référence analysé chez les concurrents : les Crew Socks d'Olive & Jet.     | **VALIDÉ** |
| Univers       | Cocooning, maison et cadeau (plaid, tasse, bois, kraft). La montagne n'apparaît que pour raconter l'origine de la matière. | **VALIDÉ** |
| Ton           | Direct, rassurant, une pointe d'humour. Jamais luxe.                                                                       | **VALIDÉ** |

## 1.1 Promesse et positionnement

Idée unique vendue par tout le marché (synthèse concurrentielle) : **l'alpaga fait mieux que le mérinos et le coton** : chaud, sec, sans odeur, et ça ne gratte pas.

Positionnement Alpoya : **la chaussette en alpaga pensée pour les vrais acheteurs français** (45–80 ans, frileux, et personnes qui offrent), transparente sur sa composition et simple à acheter, à échanger et à retourner.

## 1.2 Terrain libre et différenciation

Aucun des quatre concurrents analysés n'a d'avis en français : **la France est un terrain libre**. Leviers de différenciation retenus dans la synthèse :

| **Levier**                                      | **Pourquoi (faiblesse concurrente)**                                                | **Statut**                                                         |
|-------------------------------------------------|-------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| Pourcentage d'alpaga affiché sur chaque produit | Olive & Jet : environ 45 % d'alpaga ; avis « moins de 50 % d'alpaga ».              | VALIDÉ (valeur À DÉFINIR)                                          |
| Guide des tailles avec le tour de mollet        | Hollow Socks : mollet serré ; objection taille chez l'acheteuse cadeau.             | VALIDÉ (mesures À DÉFINIR)                                         |
| SAV et retours simples en France                | Retours vers la Nouvelle-Zélande chez Olive & Jet ; SAV injoignable chez SuriSocks. | CONDITIONNEL : seulement si une adresse de retour en France existe |
| Plus de couleurs                                | SuriSocks : gris et noir seulement.                                                 | À DÉFINIR (coloris actuels : gris chiné et noir)                   |
| Communication pour les 45+ et le cadeau         | Les pubs concurrentes montrent des randonneurs de 25–45 ans.                        | **VALIDÉ**                                                         |

## 1.3 Concurrents de référence

| **Concurrent**          | **Message**                                | **Offre**                                             | **Faille exploitable**                                       |
|-------------------------|--------------------------------------------|-------------------------------------------------------|--------------------------------------------------------------|
| Olive & Jet (référence) | « Mérinos, en mieux »                      | 20 € → 10 €/paire (4+4), garantie 99 j                | ~45 % d'alpaga, trop fines, retours vers la Nouvelle-Zélande |
| Hollow Socks            | Fibre creuse, pieds secs                   | ~25 \$/paire (2+2, 3+3 + bonnet), 99 j                | Solidité, mollet serré                                       |
| SuriSocks               | Alpaga « fait pour travailler »            | 15–25 \$/paire (2+2), 365 j                           | SAV injoignable, gris/noir seulement                         |
| Summit Alpaca           | « Ce n'est pas vous, c'est la chaussette » | 15–27 €/paire (2+1, 4+4), « 100 j » (14 j en réalité) | Garantie annoncée non tenue                                  |

# 2. Clientèle cible et personas

**Vrais acheteurs : 45–80 ans, frileux, souvent des femmes qui offrent** (synthèse concurrentielle). Le site doit leur parler en priorité, pas aux randonneurs.

| **Persona**                                | **Âge** | **Situation**                            | **Objection principale** | **Réponse sur le site**                                                     |
|--------------------------------------------|---------|------------------------------------------|--------------------------|-----------------------------------------------------------------------------|
| 1\. Frileux chronique (surtout des femmes) | 45–75   | Pieds gelés depuis des années            | « Trop fines »           | Épaisseur réelle expliquée et montrée en photo ; « chaud sans l'épaisseur » |
| 2\. Acheteuse cadeau                       | 40–75   | « Mon mari a toujours froid aux pieds »  | La taille                | Guide des tailles avec le mollet ; échange simple ; section cadeau          |
| 3\. Travailleur debout / en bottes         | 25–65   | Pieds trempés, odeur                     | La durée de vie          | Renforts et entretien (À DÉFINIR) ; « pieds secs, zéro odeur »              |
| 4\. Converti du mérinos                    | 30–60   | Mérinos cher qui bouloche                | Le prix                  | Comparatif matières ; prix par paire dans les packs                         |
| 5\. Peau sensible                          | 50 et + | La laine gratte, les élastiques marquent | Le confort               | « Ne gratte pas » ; information sur le haut de la chaussette (À DÉFINIR)    |

|                                                                                                                                                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Conséquences pour le design :** gros caractères, contrastes forts, boutons larges, parcours d'achat très court, réassurance visible (composition, retours, garantie, contact) et vocabulaire simple. |

# 3. Couleurs

Palette VALIDÉE (planche « Identité Alpoya », version finale). Elle est déjà appliquée dans config/settings_data.json via les schémas de couleurs de Dawn.

| **Nom**      | **HEX**  | **Usage**                                             | **Statut** |
|--------------|----------|-------------------------------------------------------|------------|
| Vert forêt   | \#263E34 | Logo, en-tête, titres, fonds sombres (section cadeau) | **VALIDÉ** |
| Argile       | \#B34D34 | Boutons d'achat (texte blanc), promos, étoiles d'avis | **VALIDÉ** |
| Ivoire       | \#F7F4ED | Fond principal du site                                | **VALIDÉ** |
| Beige alpaga | \#D8C5AB | Encadrés, bordures, fonds doux, rappel kraft          | **VALIDÉ** |
| Blanc        | \#FFFFFF | Cartes produit, blocs sur fond ivoire                 | **VALIDÉ** |
| Anthracite   | \#252825 | Texte courant                                         | **VALIDÉ** |

## 3.1 Règles d'usage

- **L'argile \#B34D34 est réservée aux actions d'achat** (« Ajouter au panier », « Je réchauffe mes pieds », « Offrir… »). Ne pas l'utiliser pour des éléments décoratifs : elle doit attirer l'œil vers l'achat.

- Boutons secondaires : contour vert forêt \#263E34 sur fond clair.

- Texte toujours en anthracite \#252825 ou vert forêt \#263E34 sur fond clair. Le blanc sur argile et l'anthracite sur ivoire offrent un contraste suffisant pour la lecture.

- Ne pas ajouter de nouvelle couleur sans validation de Paul.

- Lors de la PR n°1, Claude Code a signalé une limite de Dawn sur la couleur des titres. Vérifier le rendu des titres dans chaque schéma et le signaler à Paul si un titre ne s'affiche pas en vert forêt.

# 4. Polices et tailles

| **Usage**                          | **Police**     | **Graisse / style** | **Taille**                                  | **Statut**      |
|------------------------------------|----------------|---------------------|---------------------------------------------|-----------------|
| Titres H1                          | Lora           | Semi-gras 600       | 44–56 px (ordinateur)                       | **VALIDÉ**      |
| Titres H2                          | Lora           | Semi-gras 600       | 30–36 px (ordinateur)                       | **VALIDÉ**      |
| Signatures, sur-titres             | Lora           | Italique            | Selon contexte (~20–22 px dans la maquette) | **VALIDÉ**      |
| Texte courant                      | DM Sans        | Normal 400          | 17–18 px minimum                            | **VALIDÉ**      |
| Boutons                            | DM Sans        | Gras 700            | 16–18 px                                    | **VALIDÉ**      |
| Prix                               | DM Sans        | Gras 700            | ~22 px dans la maquette                     | **VALIDÉ**      |
| Petits textes (mentions, légendes) | DM Sans        | Normal              | 14 px minimum                               | **PROPOSITION** |
| Tailles sur mobile                 | Lora / DM Sans | Idem                | H1 ~32–36 px, H2 ~26–28 px, texte 17 px     | **PROPOSITION** |

Les deux polices sont disponibles gratuitement (Google Fonts) et déjà sélectionnées dans les réglages du thème. Le texte ne descend jamais sous 17 px pour le contenu principal : la cible a 45 ans et plus.

# 5. Logo et direction artistique

## 5.1 Logo (VALIDÉ)

Alpaga entier dessiné d'un trait continu, vert forêt, suivi du mot « Alpoya » en serif et de la signature « Le confort, naturellement. » en italique. Le logo a été redessiné proprement en vectoriel d'après la version validée par Paul.

| **Fichier**                        | **Usage**                                                                                     | **Statut** |
|------------------------------------|-----------------------------------------------------------------------------------------------|------------|
| alpoya-logo-horizontal (PNG / SVG) | En-tête du site sur fond clair. Déjà importé, largeur 180 px.                                 | **VALIDÉ** |
| alpoya-logo-ivoire (PNG / SVG)     | Fonds sombres (vert forêt) : pied de page, section cadeau, pubs.                              | **VALIDÉ** |
| alpoya-icone-vert (PNG / SVG)      | Alpaga seul, sans texte : petits emplacements.                                                | **VALIDÉ** |
| alpoya-pastille (PNG / SVG)        | Rond vert foncé, alpaga blanc : favicon (déjà importé), photo de profil Facebook / Instagram. | **VALIDÉ** |

Règles : ne pas redessiner, déformer, recolorer ni ajouter d'effet au logo. Toujours l'afficher dans l'en-tête : le client doit savoir chez qui il achète.

## 5.2 Direction artistique

| **Règle**                                                                                                                           | **Statut**                                                        |
|-------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| Univers cocooning, maison et cadeau : plaid crème, tasse fumante, bois, papier kraft, lumière chaude.                               | **VALIDÉ**                                                        |
| Personnes représentées : adultes de 45 ans et plus, couples, scènes de cadeau. Pas de randonneurs de 25–45 ans en image principale. | **VALIDÉ**                                                        |
| Montagne / Andes : uniquement dans la section « Notre matière », pour raconter l'origine de l'alpaga.                               | CONDITIONNEL : origine de la fibre à confirmer par le fournisseur |
| Photos produit : uniquement de vraies photos des vraies chaussettes (échantillons reçus).                                           | **VALIDÉ**                                                        |
| Images générées par IA (moodboard ChatGPT) : inspiration seulement, jamais comme photo de vente.                                    | **VALIDÉ**                                                        |
| Pas de dégradés criards, pas d'émojis dans le site, icônes en trait fin.                                                            | **PROPOSITION**                                                   |

Tant que les vraies photos n'existent pas, utiliser des blocs placeholder beiges avec la mention \[PHOTO À VENIR : description de la scène\].

# 6. Présentation des produits

## 6.1 Ce qui est connu

| **Caractéristique** | **Information**                                          | **Statut**                                                                             |
|---------------------|----------------------------------------------------------|----------------------------------------------------------------------------------------|
| Format              | Chaussettes hautes (crew)                                | **VALIDÉ**                                                                             |
| Coloris             | Gris chiné et noir                                       | **VALIDÉ**                                                                             |
| Motif               | Double losange sur la jambe, rayures sur la pointe       | **VALIDÉ**                                                                             |
| Fabrication         | Chine, via un fournisseur                                | VALIDÉ (ne pas l'afficher comme argument, ne jamais le masquer par une fausse origine) |
| Échantillons        | À commander et tester (5–6 lavages, épaisseur, solidité) | **À DÉFINIR**                                                                          |

## 6.2 Ce qui reste à définir (placeholders obligatoires)

| **Information**                                                                     | **Placeholder à utiliser**                                                      |
|-------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Composition exacte (% alpaga et autres fibres)                                      | \[À DÉFINIR : X % alpaga, Y % …\]                                               |
| Origine de la fibre d'alpaga                                                        | \[À DÉFINIR : origine de la fibre\]                                             |
| Épaisseur / grammage, renforts talon et pointe                                      | \[À DÉFINIR : épaisseur, renforts\]                                             |
| Tailles, pointures, tour de mollet                                                  | \[À DÉFINIR : S / M / L, pointures, mollet en cm\]                              |
| Entretien / lavage                                                                  | \[À DÉFINIR : selon l'étiquette du fournisseur\]                                |
| Prix unitaire et prix des packs                                                     | \[À DÉFINIR : prix\] (le 24,90 € du moodboard ChatGPT n'est pas validé)         |
| Durée de la garantie satisfait ou remboursé                                         | \[À DÉFINIR : X jours\]                                                         |
| Délais d'expédition et de livraison (expédition depuis la Chine ou stock en France) | \[À DÉFINIR : délais réels\]                                                    |
| Adresse de retour                                                                   | \[À DÉFINIR : adresse de retour\]                                               |
| Couleurs supplémentaires                                                            | \[À DÉFINIR\]                                                                   |
| Note moyenne, nombre d'avis, avis clients                                           | Rien avant les premiers vrais avis : masquer le bloc ou mettre \[AVIS À VENIR\] |
| E-mail et délai de réponse du service client                                        | \[À DÉFINIR : contact@alpoya.fr ? délai\]                                       |

## 6.3 Structure de l'offre

| **Élément**       | **Décision**                                                                                             | **Statut**                  |
|-------------------|----------------------------------------------------------------------------------------------------------|-----------------------------|
| Packs             | 1 paire, pack 3 paires (mis en avant « Recommandé »), pack 6 paires                                      | VALIDÉ (maquette V3)        |
| Prix par paire    | Affiché sur chaque pack (« soit X € la paire »)                                                          | **VALIDÉ**                  |
| Livraison offerte | Dès 3 paires                                                                                             | **VALIDÉ**                  |
| Prix d'ancrage    | Prix unitaire de référence ; prix barré sur les packs uniquement s'il correspond à un vrai prix de vente | VALIDÉ (montants À DÉFINIR) |
| Promotions        | Toujours une raison réelle à chaque promo (synthèse). Pas de fausse rareté.                              | **VALIDÉ**                  |

# 7. Structure du site

## 7.1 En-tête et navigation (VALIDÉ, maquette V3)

- Barre d'annonce (fond vert forêt) : « Livraison offerte dès 3 paires · Retours simples en France · Satisfait ou remboursé \[X\] jours ». La mention « Retours simples en France » est CONDITIONNELLE.

- Menu : Chaussettes · Idées cadeaux · Notre matière · Guide des tailles.

- Logo Alpoya visible ; icônes recherche, compte, panier.

## 7.2 Page d'accueil : ordre des sections (VALIDÉ, maquette V3)

| **\#** | **Section**                      | **Contenu**                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|--------|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | Barre d'annonce                  | Voir 7.1                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 2      | En-tête                          | Logo, menu, icônes                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| 3      | Bannière principale (hero)       | Sur-titre « Toujours froid aux pieds ? » · H1 « Ce n'est pas vous. C'est la chaussette. » · texte : le coton garde l'humidité, l'alpaga garde les pieds au chaud et au sec, sans l'épaisseur, et ne gratte pas · note et nombre d'avis (À DÉFINIR) · bouton argile « Je réchauffe mes pieds » · lien « Offrir une paire → » · ligne de preuves : % d'alpaga affiché, retours en France (CONDITIONNEL), garantie \[X\] jours · vraie photo cocooning |
| 4      | Bandeau 4 bénéfices              | Chaud sans l'épaisseur · Pieds au sec · Ne gratte pas · \[X\] % d'alpaga                                                                                                                                                                                                                                                                                                                                                                            |
| 5      | Produits / packs                 | Titre « Nos chaussettes en alpaga » · cartes 1, 3 (Recommandé), 6 paires avec prix par paire et bouton argile                                                                                                                                                                                                                                                                                                                                       |
| 6      | Comparatif matières              | Titre « La laine gratte. Le coton fait transpirer. L'alpaga, non. » · tableau coton / laine classique / alpaga Alpoya (critères qualitatifs, aucun chiffre)                                                                                                                                                                                                                                                                                         |
| 7      | Notre matière                    | Histoire de la fibre ; composition exacte affichée. CONDITIONNEL pour la partie Andes                                                                                                                                                                                                                                                                                                                                                               |
| 8      | Avis clients                     | Uniquement de vrais avis vérifiés ; masqué tant qu'il n'y en a pas                                                                                                                                                                                                                                                                                                                                                                                  |
| 9      | Guide des tailles                | Taille · pointure · tour de mollet (valeurs À DÉFINIR)                                                                                                                                                                                                                                                                                                                                                                                              |
| 10     | Section cadeau (fond vert forêt) | « Le cadeau pour celui qui a toujours froid aux pieds » · emballage kraft · échange simple · bouton argile                                                                                                                                                                                                                                                                                                                                          |
| 11     | Garanties et service client      | Satisfait ou remboursé \[X\] jours · retours (CONDITIONNEL France) · contact et délai de réponse                                                                                                                                                                                                                                                                                                                                                    |
| 12     | FAQ                              | Trop fines ? · Durée de vie ? · Lavage ? · Et si la taille ne va pas ?                                                                                                                                                                                                                                                                                                                                                                              |
| 13     | Pied de page (fond anthracite)   | Logo ivoire et signature · Mentions légales · CGV · Retours et remboursements · Contact                                                                                                                                                                                                                                                                                                                                                             |

## 7.3 Fiche produit (PROPOSITION : structure issue des analyses, pas encore rédigée)

Ordre recommandé, du haut vers le bas :

1.  Galerie : vraies photos (portées, à plat, détail du motif, épaisseur, emballage).

2.  Titre du produit, note et nombre d'avis (seulement s'il y a de vrais avis).

3.  Prix unitaire et sélecteur de pack (1 / 3 / 6) avec prix par paire et livraison offerte dès 3 paires.

4.  Sélecteurs de couleur et de taille, avec un lien « Guide des tailles (pointure + mollet) » juste à côté.

5.  Bouton argile « Ajouter au panier », puis sous le bouton : composition (% d'alpaga), garantie, retours, délai de livraison réel.

6.  Bénéfices courts : chaud sans l'épaisseur, pieds au sec, ne gratte pas, limite les odeurs.

7.  Composition et entretien (valeurs exactes du fournisseur).

8.  Guide des tailles complet.

9.  Livraison et retours : délais et adresse réels.

10. Avis clients vérifiés.

11. FAQ qui répond aux objections des personas (épaisseur, durée de vie, taille, peau sensible).

12. Bloc cadeau / produits associés.

## 7.4 Pages légales et obligatoires

| **Page**                                | **Point d'attention**                                                                                  | **Statut**       |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------|------------------|
| Mentions légales                        | Identité de l'entreprise, SIRET (en attente), hébergeur Shopify, contact                               | **À DÉFINIR**    |
| CGV                                     | Prix, livraison, paiement, rétractation, garanties                                                     | **À DÉFINIR**    |
| Retours et remboursements               | Droit de rétractation de 14 jours minimum (loi) ; adresse de retour réelle                             | **À DÉFINIR**    |
| Politique de confidentialité et cookies | Bannière de consentement aux cookies Shopify déjà active                                               | **À DÉFINIR**    |
| Mention TVA                             | Si franchise en base de TVA : « TVA non applicable, art. 293 B du CGI ». À confirmer par un comptable. | **CONDITIONNEL** |

# 8. Ton rédactionnel et arguments marketing

## 8.1 Ton (VALIDÉ)

- Direct, sûr de soi, une pointe d'humour, **jamais luxe**.

- Vouvoiement. Phrases courtes. Mots simples.

- Parler avec **les mots du client** (« pieds gelés », « toujours froid aux pieds », « ça gratte »).

- Rassurer avant tout : composition, taille, échange, contact.

## 8.2 Angles qui marchent (par ordre de priorité, synthèse)

| **\#** | **Angle**                      | **Exemple de formulation**                                                        |
|--------|--------------------------------|-----------------------------------------------------------------------------------|
| 1      | Ennemi commun (mérinos, coton) | « La laine gratte. Le coton fait transpirer. L'alpaga, non. »                     |
| 2      | Recadrer la cause              | « Ce n'est pas vous. C'est la chaussette. » / « C'est l'humidité, pas le froid. » |
| 3      | Pieds gelés                    | « Chaud sans l'épaisseur. »                                                       |
| 4      | Pieds secs, zéro odeur         | « Pieds au sec, les odeurs aussi s'en vont. »                                     |
| 5      | Zéro risque (garantie)         | « Satisfait ou remboursé \[X\] jours. »                                           |
| 6      | Prix assumé                    | Prix par paire affiché dans les packs                                             |
| 7      | Cadeau                         | « Le cadeau pour quelqu'un qui a toujours froid. »                                |

## 8.3 Textes validés à reprendre

- Sur-titre hero : « Toujours froid aux pieds ? »

- H1 : « Ce n'est pas vous. C'est la chaussette. »

- Bouton principal : « Je réchauffe mes pieds » ; bouton secondaire : « Offrir une paire → »

- Signature : « Le confort, naturellement. »

- Section cadeau : « Le cadeau pour celui qui a toujours froid aux pieds »

- Comparatif : « La laine gratte. Le coton fait transpirer. L'alpaga, non. »

## 8.4 Structure d'un message (pubs et blocs du site)

Douleur → « ce n'est pas vous » → l'alpaga → avis → garantie et offre. Pubs Meta : format static uniquement, style « fait main », phrases courtes ; le site doit reprendre les mêmes promesses que les pubs.

## 8.5 Ce que disent les clients (inspiration, ne pas copier comme avis)

Positif chez les concurrents : douceur, « câlin pour les pieds », chaud sans épaisseur, fini les odeurs, rapport qualité-prix. Négatif : trop fines, trous après quelques portées, moins de 50 % d'alpaga, mollet serré, retours coûteux à l'étranger, offre « trop belle pour être vraie ». Chaque point négatif doit trouver une réponse honnête sur le site.

# 9. Design et conversion : mobile et ordinateur

Les éléments ci-dessous sont des PROPOSITIONS de bonnes pratiques, sauf mention VALIDÉ.

## 9.1 Mobile (priorité)

- Concevoir d'abord pour le mobile : les visiteurs viendront des pubs Meta.

- Bouton d'achat visible sans faire défiler sur la fiche produit ; barre « Ajouter au panier » qui reste visible en bas de l'écran pendant le défilement.

- Boutons d'au moins 44 px de haut, pleine largeur, texte 16–18 px gras.

- Texte courant 17 px minimum, interligne généreux, paragraphes de 2–3 lignes.

- Tableaux (comparatif, tailles) lisibles : défilement horizontal dans un cadre, ou présentation en cartes.

- Menu simple, peu d'entrées ; pas de pop-up qui couvre l'écran à l'arrivée.

- Images compressées pour un chargement rapide.

## 9.2 Ordinateur

- Largeur de contenu maximale d'environ 1200 px, centrée (maquette V3).

- Hero en deux colonnes : texte à gauche, photo à droite ; une seule colonne sur mobile.

- Packs sur trois colonnes, le pack 3 paires encadré en argile avec l'étiquette « Recommandé » (VALIDÉ).

## 9.3 Conversion

- Un seul appel à l'action principal par écran, toujours en argile.

- Réassurance juste sous le bouton d'achat : composition, garantie, retours, délai.

- Prix par paire et livraison offerte dès 3 paires visibles près du sélecteur de pack.

- Guide des tailles accessible en un clic depuis le sélecteur de taille.

- Contact facile à trouver (en-tête ou pied de page, page Contact).

- Contraste suffisant partout ; liens soulignés ; aucune information transmise par la couleur seule.

# 10. Erreurs à éviter

| **Erreur**                                                                             | **Pourquoi**                                                     |
|----------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Chiffres non prouvés (« 3x plus chaud », etc.)                                         | Synthèse : à éviter ; risque de publicité trompeuse.             |
| Promesses de santé                                                                     | Synthèse : à éviter.                                             |
| Fausse rareté, faux compte à rebours                                                   | Synthèse : à éviter ; perte de confiance.                        |
| Garantie annoncée mais non tenue                                                       | Faille de Summit Alpaca (100 j annoncés, 14 j réels).            |
| Reprendre les avis des concurrents ou inventer des avis                                | Synthèse : à éviter ; illégal.                                   |
| « Fabriqué en France », drapeau, « marque française » ambigu, domaine « alpoyafrance » | Produit fabriqué en Chine : pratique commerciale trompeuse.      |
| Promettre des retours en France sans adresse en France                                 | Reproduirait la faille d'Olive & Jet et serait faux.             |
| Photos IA présentées comme le produit                                                  | Le client reçoit autre chose : retours et mauvais avis.          |
| Univers randonnée / jeunes sportifs en image principale                                | Ce n'est pas la vraie cible (45–80 ans, cadeau).                 |
| Boutons d'achat dans une autre couleur que l'argile                                    | Règle de conversion validée.                                     |
| Laisser du texte anglais de démonstration                                              | Site 100 % français.                                             |
| Masquer le pourcentage d'alpaga                                                        | C'est le premier argument de transparence face aux concurrents.  |
| Publier le thème ou modifier Horizon / dupliquer dawn/main                             | Décisions réservées à Paul ; duplication = perte du lien GitHub. |
| Inventer une information manquante                                                     | Toujours un placeholder \[À DÉFINIR : …\].                       |

# 11. Récapitulatif : validé et à définir

| **Sujet**                                             | **Statut**      | **Détail**                                          |
|-------------------------------------------------------|-----------------|-----------------------------------------------------|
| Nom, signature, domaine                               | **VALIDÉ**      | Alpoya · « Le confort, naturellement. » · alpoya.fr |
| Logo et favicon                                       | **VALIDÉ**      | Fichiers alpoya-logo, déjà en place                 |
| Couleurs                                              | **VALIDÉ**      | 6 couleurs, appliquées (PR n°1)                     |
| Polices                                               | **VALIDÉ**      | Lora + DM Sans, appliquées (PR n°1)                 |
| Direction artistique                                  | **VALIDÉ**      | Cocooning / cadeau ; vraies photos uniquement       |
| Structure de la page d'accueil                        | **VALIDÉ**      | 13 sections (maquette V3)                           |
| Accroche et boutons                                   | **VALIDÉ**      | Voir 8.3                                            |
| Packs 1/3/6 et livraison offerte dès 3 paires         | **VALIDÉ**      | Montants à définir                                  |
| Structure de la fiche produit                         | **PROPOSITION** | À valider par Paul                                  |
| Prix                                                  | **À DÉFINIR**   | Unitaire et packs                                   |
| Composition, origine de la fibre, épaisseur, renforts | **À DÉFINIR**   | Fournisseur + test des échantillons                 |
| Tailles et mollet                                     | **À DÉFINIR**   | Fournisseur                                         |
| Garantie (durée)                                      | **À DÉFINIR**   |                                                     |
| Délais de livraison, adresse de retour                | **À DÉFINIR**   | Expédition depuis la Chine ou stock en France ?     |
| Couleurs supplémentaires                              | **À DÉFINIR**   |                                                     |
| Photos produit                                        | **À DÉFINIR**   | Après réception des échantillons                    |
| Avis clients                                          | **À DÉFINIR**   | Après les premières ventes                          |
| SIRET, mentions légales, CGV, TVA                     | **À DÉFINIR**   | Micro-entreprise en cours de déclaration            |
| Contact service client                                | **À DÉFINIR**   | E-mail et délai de réponse                          |

|                                                                                                                                                                                                                                                                |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Première tâche suggérée pour Claude Code :** construire la page d'accueil selon la section 7.2, avec tous les placeholders visibles, en français, dans une pull request unique, puis expliquer simplement à Paul ce qui a été fait et ce qu'il doit fournir. |
