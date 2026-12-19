# Travaux-Inou — instructions projet

## Contexte

- Site vitrine de **Travaux-Inou**, entreprise de rénovation intérieure en Île-de-France.
- Le site tient en **un seul fichier** : `index.html` (HTML, CSS et JS inline, images embarquées).
- Pas de framework, pas d'étape de build, pas de dépendances externes sauf demande explicite de l'utilisateur.
- Toute modification du site se fait donc directement dans `index.html`, avec prudence : le fichier est volumineux car il embarque ses images. Lire la zone concernée avant d'éditer, et préférer des changements ciblés.

## Contenu et ton

- Le site est en **français** : garder un français correct, ton professionnel, clair et rassurant.
- Zone d'intervention : toute l’Île-de-France.
- Prestations connues sur le site : rénovation complète, peinture et enduit, placo et cloisons, parquet, carrelage et faïence, salle de bains et cuisine, plomberie, électricité.
- Publics : particuliers, syndics et gestionnaires, agences et investisseurs, entreprises du BTP (sous-traitance), candidats recrutement.
- **Ne jamais inventer** de prix, avis clients, certifications, garanties, assurances ou délais qui ne figurent pas déjà dans le site ou n'ont pas été fournis par l'utilisateur. Si une information manque, le signaler ou proposer un texte neutre entre crochets.

## Identité visuelle à préserver

- Couleurs principales : bleu marine `#142740`, doré `#c5a052` (accent) et `#95701e` (texte accent), fonds `#faf9f6`, `#fff`, `#f5f3ee`.
- Typographies en place : Arial (texte/UI), Georgia (titres hero historiques).
- Breakpoints existants : 900 px (tablet/mobile) et 560 px (petit mobile). Vérifier le rendu mobile à chaque changement de layout.
- Focus clavier visible (`:focus-visible`, outline dorée) : ne pas le supprimer.

## IDs et ancres à ne jamais renommer

Ces identifiants sont utilisés par la navigation, le JS inline et le formulaire ; les renommer casse le site :

- Conteneurs/sections : `page-container`, `estimation`, `prestations`, `fournisseurs`, `faq`, `devis`, `contact`, `realisations`
- Estimation : `area9`, `budget9`, `estimateLink`
- Formulaire : `nom`, `tel`, `ville`, `surface`, `type`, `travaux`

## Comportements fonctionnels à préserver

- Sliders **avant/après** des réalisations (input range superposé, `clip-path`).
- Widget **estimation** lié à la surface et au budget (`area9` / `budget9`).
- Formulaire de contact/devis `#contact` et ses champs.
- Navigation par ancres internes et menu mobile.

## Agents spécialisés du projet

Définitions dans `.opencode/agents/` :

- `designer-ui` — UI/UX, CSS, responsive, cohérence visuelle.
- `contenu-seo` — textes FR, SEO, devis, FAQ, pages pros/recrutement.
- `dev-front` — JS inline, refacto prudente du mono-fichier.
- `reviewer` — relecture seule : accessibilité, responsive, ancres, images, formulaire, performance.

Commandes projet dans `.opencode/commands/` : `/qa-site`, `/seo-contenu`, `/design-site`, `/dev-site`.

Skill projet : `.opencode/skills/travaux-inou/SKILL.md` (référentiel du site, à charger quand pertinent).

## Vérifications après modification du site

1. Ouvrir `index.html` dans un navigateur (ou servir le dossier) et vérifier le rendu desktop **et** mobile.
2. Tester les sliders avant/après, le widget d'estimation et l'envoi/validation du formulaire.
3. Contrôler les ancres de navigation (`#estimation`, `#prestations`, `#faq`, `#devis`, `#contact`, `#realisations`…).
4. Vérifier l'accessibilité de base : `alt` des images, labels des champs, focus visible, contrastes.
5. Signaler tout point d'attention hérité plutôt que de le corriger silencieusement hors demande.
