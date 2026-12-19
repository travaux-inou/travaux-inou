---
name: Travaux-Inou
description: Référentiel du site Travaux-Inou (rénovation intérieure en Île-de-France) — identité visuelle, prestations, IDs/ancres à préserver, ton et interdits. À charger avant toute modification de contenu, design ou code de index.html.
---

# Travaux-Inou — référentiel du site

Site vitrine mono-fichier `index.html` (HTML/CSS/JS inline, images embarquées).
Entreprise de rénovation intérieure en Île-de-France. Langue du site : français.

## Identité visuelle

- Bleu marine principal : `#142740` ; doré accent : `#c5a052` ; doré texte : `#95701e`
- Fonds : `#faf9f6`, `#fff`, `#f5f3ee` ; texte : `#17263d`, secondaire `#46546a`
- Polices : Arial (texte/UI), Georgia (titres hero historiques)
- Breakpoints : 900 px (tablet/mobile) et 560 px (petit mobile)
- Focus clavier : outline dorée 2–3 px via `:focus-visible` — ne pas supprimer

## Prestations (ne pas en inventer d'autres)

1. Rénovation complète
2. Peinture et enduit
3. Placo et cloisons
4. Parquet
5. Carrelage et faïence
6. Salle de bains et cuisine
7. Plomberie
8. Électricité

## Publics et sections

- Particuliers : devis/estimation, conseils travaux, FAQ, réception de chantier
- Professionnels : syndics et gestionnaires, agences et investisseurs, entreprises du BTP
- Recrutement et sous-traitance : rejoindre l'équipe, collaborer en sous-traitance
- Réalisations « Avant, après » avec sliders interactifs
- Fournisseurs/enseignes matériaux cités sur le site

## IDs / ancres — à ne jamais renommer

- Sections : `page-container`, `estimation`, `prestations`, `fournisseurs`, `faq`, `devis`, `contact`, `realisations`
- Estimation : `area9`, `budget9`, `estimateLink`
- Formulaire `contact` : `nom`, `tel`, `ville`, `surface`, `type`, `travaux`

## Comportements à préserver

- Sliders avant/après (`input[type=range]` + `clip-path`), utilisables au clavier
- Widget d'estimation surface/budget
- Formulaire de contact/devis et navigation par ancres + menu mobile

## Ton et interdits

- Ton : professionnel, clair, rassurant, concret (vocabulaire du bâtiment).
- SEO local honnête : Île-de-France et ses huit départements ; citer une commune seulement si elle éclaire la demande du visiteur.
- **Interdits** : inventer prix, avis clients, certifications, garanties/assurances, délais, fournisseurs ou prestations absents du site ; ajouter framework/CDN/build sans demande explicite.
- Point de vigilance hérité : vérifier le H1 de la route active, pas le total du document.
