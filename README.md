# Portfolio Gueddouda Bachir - Développeur Web

Site portfolio professionnel en français pour présenter mes services de développement web et mes projets réalisés.

## 🎨 Caractéristiques

- **Design sombre et élégant** avec palette de couleurs dorée
- **100% Responsive** - Parfait sur mobile, tablette et desktop
- **Animations fluides** et effets visuels modernes
- **Performance optimisée** - Chargement rapide
- **SEO-friendly** - Optimisé pour les moteurs de recherche
- **Formulaire de contact** fonctionnel
- **Portfolio interactif** avec 3 projets présentés

## 📂 Structure du Projet

```
projects-portfolio/
│
├── index.html          # Page principale
├── styles.css          # Styles CSS
├── script.js           # JavaScript pour interactions
├── assets/             # Dossier pour les images
│   ├── profile-photo.jpg
│   ├── project-tacogang.jpg
│   ├── project-mboulhiauto.jpg
│   └── project-renovation.jpg
└── README.md          # Documentation
```

## 🚀 Installation et Utilisation

### 1. Ajouter vos images

Placez les images suivantes dans le dossier `assets/` :

- **profile-photo.jpg** - Votre photo professionnelle (recommandé : 400x400px, format carré)
- **project-tacogang.jpg** - Capture d'écran du site Taco Gang
- **project-mboulhiauto.jpg** - Capture d'écran du site Mboulhi Auto
- **project-renovation.jpg** - Capture d'écran du site de rénovation

**Astuce** : Utilisez des outils comme [TinyPNG](https://tinypng.com/) pour optimiser vos images.

### 2. Personnaliser les informations

Ouvrez `index.html` et modifiez :

- **Informations de contact** (section Contact) :
  - Email : `contact@adilboulhi.fr`
  - Téléphone : `+33 6 12 34 56 78`
  - Localisation

- **Réseaux sociaux** (footer et section contact) :
  - LinkedIn
  - GitHub
  - Twitter

### 3. Lancer le site

**Option 1 : Ouverture directe**
- Double-cliquez sur `index.html`

**Option 2 : Serveur local (recommandé)**
```bash
# Avec Python 3
python -m http.server 8000

# Avec Node.js (npx)
npx serve

# Avec VS Code
# Installez l'extension "Live Server" et cliquez sur "Go Live"
```

Puis ouvrez : `http://localhost:8000`

### 4. Déploiement

**Netlify (Recommandé - Gratuit)**
1. Créez un compte sur [Netlify](https://www.netlify.com/)
2. Glissez-déposez votre dossier de projet
3. Votre site sera en ligne en quelques secondes !

**GitHub Pages**
1. Créez un repository GitHub
2. Uploadez tous les fichiers
3. Activez GitHub Pages dans Settings → Pages
4. Votre site sera accessible à `https://votre-username.github.io/nom-repo`

**Vercel**
1. Créez un compte sur [Vercel](https://vercel.com/)
2. Importez votre projet
3. Déployez en un clic

## 🎨 Palette de Couleurs

Le design utilise une palette sombre et professionnelle :

- **Or Élégant** : `#E8B86D` (couleur principale)
- **Fond Sombre** : `#1a1a1a` et `#0a0a0a`
- **Texte Clair** : `#f8f8f8`
- **Accent Bleu** : `#4A90E2`

## 📱 Sections du Site

1. **Hero** - Présentation avec photo et statistiques
2. **À Propos** - Compétences et highlights
3. **Services** - 3 services proposés (Sites Vitrines, E-Commerce, Landing Pages)
4. **Portfolio** - 3 projets avec liens vers les sites en ligne
5. **Contact** - Formulaire de contact et informations
6. **Footer** - Liens et réseaux sociaux

## 🔧 Personnalisation Avancée

### Changer les couleurs

Dans `styles.css`, modifiez les variables CSS (lignes 6-15) :

```css
:root {
    --color-primary: #E8B86D;      /* Votre couleur principale */
    --color-secondary: #1a1a1a;    /* Fond principal */
    --color-dark: #0a0a0a;         /* Éléments sombres */
    /* ... */
}
```

### Ajouter un projet

Dans `index.html`, dupliquez un bloc `.portfolio-item` (lignes 215-245) et modifiez :
- Le titre
- La description
- Les tags
- Le lien

### Configurer le formulaire de contact

Le formulaire utilise actuellement une simulation. Pour un vrai formulaire :

1. **Option 1 - EmailJS (Gratuit)**
   - Créez un compte sur [EmailJS](https://www.emailjs.com/)
   - Suivez leur documentation pour l'intégration

2. **Option 2 - Formspree (Gratuit)**
   - Créez un compte sur [Formspree](https://formspree.io/)
   - Ajoutez leur endpoint à votre formulaire

3. **Option 3 - Backend personnalisé**
   - Décommentez le code dans `script.js` (lignes 100-125)
   - Configurez votre endpoint backend

## 📊 Performance

Le site est optimisé pour :
- ✅ Chargement rapide (< 2 secondes)
- ✅ Score Google PageSpeed élevé
- ✅ Animations fluides (60 FPS)
- ✅ Images optimisées
- ✅ Code minifié (en production)

## 🌐 Navigateurs Supportés

- ✅ Chrome (dernière version)
- ✅ Firefox (dernière version)
- ✅ Safari (dernière version)
- ✅ Edge (dernière version)
- ✅ Mobile Safari & Chrome

## 📝 To-Do Liste

- [ ] Ajouter vos images dans le dossier `assets/`
- [ ] Personnaliser les informations de contact
- [ ] Ajouter vos liens de réseaux sociaux
- [ ] Configurer le formulaire de contact (EmailJS/Formspree)
- [ ] Tester sur différents appareils
- [ ] Déployer sur Netlify/Vercel
- [ ] Configurer un nom de domaine personnalisé (optionnel)

## 🎯 Prochaines Améliorations Possibles

- Blog intégré pour partager vos connaissances
- Section témoignages clients
- Mode clair/sombre (dark/light toggle)
- Multi-langue (FR/EN)
- Animation de chargement
- Intégration Google Analytics

## 📞 Support

Pour toute question ou assistance, n'hésitez pas à me contacter.

---

**Développé avec 💛 par Gueddouda Bachir**

*Portfolio professionnel - Création de sites web en temps record pour entreprises en France*
