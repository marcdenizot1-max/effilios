# Effilios — Ingénierie Énergie & Bâtiment

## Description du projet

Site vitrine d'**Effilios**, bureau d'études spécialisé en énergie et environnement du bâtiment, basé à Poitiers (86000). Le site cible principalement les **collectivités territoriales** et le **secteur tertiaire** (établissements publics, promoteurs, gestionnaires de patrimoine).

- **SIREN** : 501596555
- **Adresse** : 38 passage du Belvédère, 86000 Poitiers
- **Téléphone** : 05 49 03 22 86
- **Qualification OPQIBI** : https://www.opqibi.com/fiche/2298

## Structure du site

```
effilios/
├── site/
│   ├── index.html              ← Page d'accueil
│   ├── pages/
│   │   ├── evaluer-decider.html
│   │   ├── realiser.html
│   │   ├── controler-suivre.html
│   │   ├── bati-ancien.html
│   │   ├── qai.html
│   │   ├── contact.html
│   │   ├── carrieres.html
│   │   └── mentions-legales.html
│   └── assets/
│       ├── css/
│       └── images/
├── CLAUDE.md
└── .claude/
```

## Commandes de développement

```bash
# Serveur de développement local (Python)
python3 -m http.server 8080 --directory site/

# Avec Node.js (npx)
npx serve site/ -p 8080

# Validation HTML
npx html-validate site/**/*.html

# Build Tailwind CSS en production (si configuré)
npx tailwindcss -i ./site/assets/css/input.css -o ./site/assets/css/output.css --minify
```

## Règles de style

### Technologies
- **HTML5 sémantique** : utiliser `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<aside>`
- **Tailwind CSS** : via CDN en développement, build en production
- **Pas de framework JS** : HTML/CSS pur, JavaScript vanilla uniquement si nécessaire
- **Responsive-first** : breakpoints Tailwind (`sm:`, `md:`, `lg:`, `xl:`)

### Palette de couleurs Effilios
```
--effilios-blue:    #0B3D6B   (bleu marine — expertise, confiance)
--effilios-green:   #00A878   (vert émeraude — durabilité, énergie)
--effilios-amber:   #F59E0B   (ambre — action, chaleur)
--effilios-dark:    #1E293B   (slate foncé — texte principal)
--effilios-light:   #F8FAFC   (blanc cassé — fond)
```

### Conventions de code
- Indentation : 2 espaces
- Classes Tailwind : ordre alphabétique par catégorie (layout → spacing → colors → typography)
- Images : toujours renseigner l'attribut `alt` de manière descriptive
- Liens internes : chemins relatifs (`../pages/contact.html`)
- Pas de styles inline sauf exceptions justifiées

### Copywriting
- Ton : professionnel, expert, orienté bénéfices client
- Cibles : **collectivités** (mairies, intercommunalités, syndicats d'énergie), **tertiaire** (bureaux, ERP, hôpitaux, universités)
- Éviter le jargon technique pur — traduire en bénéfices concrets (économies, conformité, confort)
- CTA principaux : "Entamez la conversation" → `/pages/contact.html`

## Instincts ECC (Extended Context Coding)

### Vérification systématique
L'IA doit **toujours** vérifier :
1. **Intégrité des liens** : chaque `href` doit pointer vers un fichier existant dans `site/` — aucun lien mort
2. **Cohérence de marque** : les textes et visuels doivent refléter les valeurs d'Effilios (rigueur technique, approche globale, ancrage territorial Nouvelle-Aquitaine)
3. **Accessibilité** : attributs `alt` sur toutes les images, contrastes suffisants (WCAG AA), structure de titres logique (h1 → h2 → h3)
4. **Cohérence des services** : les 4 piliers (Évaluer & Décider, Réaliser, Contrôler & Suivre, Spécialités) doivent être mentionnés de manière cohérente sur toutes les pages
5. **Informations légales** : SIREN, adresse et téléphone doivent correspondre aux données officielles

### À ne jamais faire
- Inventer des certifications ou qualifications non vérifiées
- Créer des liens vers des pages inexistantes sans les créer
- Utiliser des images génériques non pertinentes pour le secteur BTP/énergie
- Modifier les informations de contact sans validation

### Périmètre métier Effilios
- CVC (Chauffage, Ventilation, Climatisation)
- Plomberie / Fluides
- Électricité courants forts/faibles
- RE2020, RT Existant, DPE, BBC
- BDNA (Bâtiment Durable Nouvelle Aquitaine)
- HQE (Haute Qualité Environnementale)
- QAI (Qualité de l'Air Intérieur)
- ECRAINS (démarche ADEME QAI)
- Commissionnement / Rétro-commissionnement
- Bâti ancien & Monuments Historiques
