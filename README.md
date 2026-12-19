# Travaux-Inou — Site vitrine

Site vitrine de **Travaux-Inou**, entreprise de rénovation intérieure en
Île-de-France (peinture, placo, parquet, carrelage, salle de bains, cuisine,
plomberie, électricité).

Le site est un **mono-fichier** : pas de framework, pas d'étape de build,
pas de dépendances externes. Il est prêt à être publié tel quel.

## Déploiement (GitHub Pages)

Publier **à la racine du dépôt** les fichiers suivants :

| Fichier | Rôle |
|---|---|
| `index.html` | Le site complet (HTML, CSS, JS et images embarquées en WebP base64) |
| `favicon.png` | Logo affiché dans l'onglet du navigateur |
| `realisation-sejour-apres.webp` | Photo « après » de la 1ʳᵉ réalisation (chargée en différé) |

Dans les réglages GitHub Pages du dépôt : *Settings → Pages → Source :
Branch* (branche principale, dossier `/ (root)`).

## Aperçu local

Ouvrir directement `index.html` dans un navigateur, ou servir le dossier :

```bash
python3 -m http.server 8000
# puis http://localhost:8000
```

## Structure

```
index.html                  Site complet (mono-fichier)
favicon.png                 Icône d'onglet
realisation-sejour-apres.webp
assets-source/              Photos et logo originaux (non publiés, voir .gitignore)
backups/                    Sauvegardes des versions précédentes (non publiées)
.opencode/                  Agents, commandes et skill du projet
AGENTS.md                   Instructions projet (contexte, règles, vérifications)
```

## Navigation

Le site utilise un routeur par ancres (`#/…`). Pages principales :
`#/index`, `#/prestations`, `#/realisations`, `#/professionnels`,
`#/entreprise`, `#/conseils`, `#/recrutement`, `#/estimation`, `#/contact`.

⚠️ **IDs à ne jamais renommer** (utilisés par la navigation et le JS) :
`page-container`, `estimation`, `prestations`, `faq`, `devis`, `contact`,
`realisations`, `area9`, `budget9`, `estimateLink` (page Estimation),
`nom`, `tel`, `ville`, `surface`, `type`, `travaux` (formulaire).
Le calculateur de la page d'accueil utilise ses propres IDs
(`areaHome`, `budgetHome`, `estimateLinkHome`) : les deux blocs sont
indépendants.

## Fonctionnalités

- Sliders **avant/après** sur les réalisations (`clip-path`, curseur
  souris/tactile/clavier), filtres par pièce et visionneuse plein écran.
- **Estimation** interactive : surface → budget indicatif (base 500 €/m²,
  non contractuelle), résultat repris dans le lien WhatsApp.
- **Formulaire de contact** : ouvre WhatsApp ou la messagerie (aucun
  backend, aucune donnée stockée sur le site), avec cases « Type de
  travaux » (dont « Je ne sais pas encore ») reprises dans le message.
- Menu mobile, focus clavier visible, responsive (breakpoints 900 px et
  560 px), méta-données par page pour le SEO local Île-de-France.

## Coordonnées

- Téléphone / WhatsApp : 07 64 41 77 27
- E-mail : idir.mdj@gmail.com
- Zone d'intervention : toute l'Île-de-France

## Avant de publier

- Vérifier le rendu desktop **et** mobile, les sliders avant/après, le
  widget d'estimation et l'envoi du formulaire (voir `AGENTS.md`).
- Ne jamais inventer de prix, avis, certifications ou garanties absents
  du site ou non fournis par l'entreprise.
