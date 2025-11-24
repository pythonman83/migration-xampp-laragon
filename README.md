# 🚀 Guide de Migration XAMPP vers LARAGON

![Version](https://img.shields.io/badge/version-1.0-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.0-7952B3?logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/license-Educational-green.svg)

## 📖 Description

Guide interactif et complet destiné aux débutants pour migrer une application MVC PDO de XAMPP vers LARAGON. Ce tutoriel pas à pas couvre tous les aspects de la migration, de l'installation à la vérification finale du fonctionnement de l'application.

### 🎯 Public cible

- Apprenants en développement web
- Débutants en environnement de développement PHP
- Étudiants de la formation **REMN 2025** à **MODE 83**
- Développeurs souhaitant passer de XAMPP à LARAGON

## ✨ Fonctionnalités principales

### 📚 Contenu pédagogique

- **10 étapes détaillées** de migration avec instructions claires
- **Tableaux comparatifs** XAMPP vs LARAGON
- **Exemples de code** avec syntaxe colorée
- **Alertes et avertissements** pour éviter les erreurs courantes
- **Checklist interactive** pour suivre la progression
- **Ressources supplémentaires** et liens utiles

### 🎨 Interface utilisateur

- **Design moderne** avec dégradés et animations
- **Navigation intuitive** avec barre de progression
- **Responsive design** compatible mobile, tablette et desktop
- **Mode sombre** pour les blocs de code
- **Bouton "Retour en haut"** pour navigation rapide
- **Boutons de copie** pour les exemples de code
- **Animations au scroll** pour une expérience fluide

### 🛠️ Fonctionnalités interactives

- Indicateur de progression visuel
- Checkboxes pour cocher les étapes complétées
- Cartes d'étapes repliables/dépliables
- Copie rapide des exemples de code
- Navigation fluide entre sections
- Console de débogage avec message de bienvenue

## 🗂️ Structure du contenu

### Les 10 étapes de migration

1. **Installation de LARAGON** - Téléchargement et configuration initiale
2. **Configuration de LARAGON** - Paramétrage de l'environnement
3. **Créer un Virtual Host** - Configuration du domaine local
4. **Migrer les fichiers** - Copie de l'application depuis XAMPP
5. **Migrer la base de données** - Export/Import avec phpMyAdmin
6. **Adapter le fichier de configuration** - Modification des paramètres de connexion
7. **Vérifier les chemins d'accès** - Ajustement des paths
8. **Tester l'application** - Vérifications fonctionnelles
9. **Dépannage** - Solutions aux problèmes courants
10. **Ressources et conclusion** - Documentation et outils complémentaires

## 📋 Prérequis

### Connaissances requises

- Bases en HTML/CSS
- Notions de PHP
- Compréhension du modèle MVC
- Utilisation de MySQL/phpMyAdmin

### Logiciels nécessaires

- **Windows** 10/11 (64 bits recommandé)
- **LARAGON** (version récente)
- **Navigateur web** moderne (Chrome, Firefox, Edge)
- **Application MVC PDO** existante sous XAMPP

## 🚀 Utilisation

### Démarrage rapide

1. Ouvrir le fichier `index.html` dans un navigateur web
2. Suivre les étapes dans l'ordre numérique
3. Cocher les checkboxes au fur et à mesure
4. Copier les exemples de code avec les boutons dédiés
5. Consulter les alertes et conseils pour éviter les erreurs

### Navigation

- **Barre de navigation supérieure** : accès rapide aux sections
- **Indicateur de progression** : visualisation de l'avancement
- **Bouton "Retour en haut"** : retour rapide en début de page
- **Cartes d'étapes** : cliquer sur les titres pour naviguer

## 🎨 Technologies utilisées

### Frontend

- **HTML5** - Structure sémantique
- **CSS3** - Styles modernes avec variables CSS et gradients
- **JavaScript ES6+** - Interactions et animations
- **Bootstrap 5.3.0** - Framework CSS responsive
- **Bootstrap Icons** - Bibliothèque d'icônes

### Fonctionnalités JavaScript

- Animation au scroll (fade-in, slide-up)
- Indicateur de progression dynamique
- Gestion des checkboxes avec persistance visuelle
- Copie dans le presse-papier
- Smooth scroll pour la navigation
- Toggle du bouton "Back to top"

## 📐 Architecture technique

### Structure CSS

```
Variables CSS personnalisées
├── Couleurs primaires et secondaires
├── Thème sombre pour code
└── Espacements et typographie

Composants stylisés
├── Hero section avec gradient
├── Cards d'étapes avec hover effects
├── Blocs de code avec syntax highlighting
├── Alertes personnalisées (info, warning, success)
├── Tableaux comparatifs responsive
└── Indicateur de progression fixe
```

### Structure JavaScript

```
Fonctions principales
├── animateOnScroll() - Animations des éléments
├── updateProgress() - Mise à jour de l'indicateur
├── scrollToSection() - Navigation fluide
├── toggleBackToTop() - Affichage bouton retour
├── copyCode() - Copie des exemples
└── Event listeners - Gestion des interactions
```

## 🎓 Contexte pédagogique

### Création

- **Auteur** : Jean-Claude Lugo
- **Organisation** : MODE 83
- **Formation** : REMN (Responsable d'Espace de Médiation Numérique) 2025
- **Localisation** : Draguignan, France

### Objectifs pédagogiques

- Comprendre les différences entre XAMPP et LARAGON
- Maîtriser le processus de migration d'environnement
- Acquérir l'autonomie dans la gestion d'environnements de développement
- Développer les compétences en débogage et résolution de problèmes

## 🔧 Personnalisation

### Modifier les couleurs

Les couleurs sont définies via des variables CSS dans `:root` :

```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #10b981;
    --warning-color: #f59e0b;
    --danger-color: #ef4444;
    --dark-color: #1e293b;
    --light-bg: #f8fafc;
}
```

### Ajouter des étapes

1. Dupliquer une carte `.step-card` existante
2. Modifier le numéro dans `.step-number`
3. Adapter le contenu dans `.step-content`
4. Ajouter un point dans `.progress-indicator`

## 📱 Responsive Design

Le guide s'adapte automatiquement aux différentes tailles d'écran :

- **Desktop** (> 992px) : Affichage complet avec sidebar
- **Tablette** (768px - 991px) : Layout adapté
- **Mobile** (< 768px) : Navigation empilée, cards full-width

## 🐛 Dépannage courant

### Le guide ne s'affiche pas correctement

- Vérifier la connexion internet (Bootstrap CDN)
- Utiliser un navigateur moderne à jour
- Désactiver les bloqueurs de scripts

### Les animations ne fonctionnent pas

- Vérifier que JavaScript est activé
- Ouvrir la console développeur (F12) pour voir les erreurs
- Recharger la page (Ctrl + F5)

## 📚 Ressources complémentaires

### Documentation officielle

- [LARAGON](https://laragon.org/docs/) - Documentation complète
- [Bootstrap 5](https://getbootstrap.com/docs/5.3/) - Framework CSS
- [PHP.net](https://www.php.net/manual/fr/) - Manuel PHP

### Tutoriels recommandés

- Migration XAMPP vers LARAGON
- Architecture MVC en PHP
- PDO et sécurité des requêtes SQL

## 📝 Notes de version

### Version 1.0 (Novembre 2025)

- ✅ Version initiale complète
- ✅ 10 étapes de migration détaillées
- ✅ Interface responsive et interactive
- ✅ Animations et effets visuels
- ✅ Système de copie de code
- ✅ Checklist interactive
- ✅ Documentation exhaustive

## 🤝 Contribution

Ce guide est créé à des fins éducatives pour MODE 83. Pour toute suggestion d'amélioration :

1. Noter les points à améliorer
2. Tester les modifications en local
3. Documenter les changements
4. Partager les retours avec l'équipe pédagogique

## 📜 Licence

**Usage éducatif** - Ce guide est destiné aux apprenants de MODE 83 et peut être utilisé librement dans un contexte pédagogique.

## 👤 Auteur

**Jean-Claude Lugo**
- Formateur / Médiateur numérique
- MODE 83 - Draguignan
- Formation REMN 2025

---

## 🎉 Remerciements

Merci aux apprenants de la formation REMN 2025 pour leur participation active et leurs retours constructifs qui ont permis d'améliorer ce guide.

---

**Créé avec ❤️ pour la formation REMN 2025 à MODE 83**

*Dernière mise à jour : Novembre 2025*
