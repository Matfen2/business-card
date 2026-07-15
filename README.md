# 🃏 Business Card

Une carte de visite interactive réalisée en HTML/CSS pur, déployée sur Netlify.

🔗 **Démo live** : [matfen-business-card.netlify.app](https://matfen-business-card.netlify.app)

---

## Aperçu

Carte de visite personnelle avec photo de profil, nom, titre et liens vers les réseaux sociaux, sur un fond d'image avec overlay.

---

## Stack

- HTML5
- CSS3 (Flexbox, transitions, media queries)
- [Font Awesome 6](https://fontawesome.com/) : icônes GitHub, LinkedIn, Email
- [Google Fonts](https://fonts.google.com/) : police Inter
- [Netlify](https://netlify.com/) : hébergement statique

---

## Fonctionnalités

- ✅ Centrage vertical et horizontal avec Flexbox
- ✅ Image de fond couvrant toute la carte (`background-size: cover`)
- ✅ Overlay semi-transparent pour la lisibilité du texte
- ✅ Photo de profil circulaire avec bordure
- ✅ Liens réseaux sociaux avec icônes et effet hover
- ✅ Responsive mobile (media query 480px)
- ✅ Accessibilité : `aria-label` sur les liens icônes, `mailto:` bien formé

---

## Structure

```
business-card/
├── index.html
├── styles.css
├── profil.jpg
└── tron.jpg
```

---

## Lancer le projet

Aucune dépendance, aucun build. Ouvre simplement `index.html` dans un navigateur.

```bash
git clone https://github.com/Matfen2/business-card.git
cd business-card
# Ouvrir index.html dans le navigateur
```

---

## Ce que j'ai appris

- Éviter les conflits de déclarations `transition` (une seule suffit)
- L'importance de `display: inline-block` pour que `transform: scale()` fonctionne sur un `<a>`
- Utiliser `background-size: cover` plutôt que `auto` pour couvrir un conteneur
- Préférer `position: relative` + Flexbox sur le body à `position: absolute` pour centrer une carte
- Bonnes pratiques d'accessibilité sur les liens icônes

---

## Auteur

**Mathieu FENOUIL** - Développeur Full-Stack  
[GitHub](https://github.com/Matfen2) · [LinkedIn](https://www.linkedin.com/in/mathieu-fenouil-développeur-full-stack/)