# Portfolio – Daniela Mylene OBIANG NDONG

Portfolio personnel en une seule page, en HTML et CSS, avec un peu de JavaScript pour le formulaire de contact. Le design reprend la maquette réalisée sur Canva.

## Sections

- **Accueil** : titre « PORTFOLIO », portrait, liens LinkedIn et GitHub
- **Moi** : présentation, badge « Étudiante en 3e année », carte de contact
- **Parcours** : éducation, certifications, compétences techniques, expériences détaillées, langues, centres d'intérêts, atouts
- **Projets** : projets en cours, de 2025 et de 2026
- **Échangeons** : formulaire de contact

## Structure du projet

```
.
├── index.html
├── README.md
└── assets/
    ├── photo-hero.jpg
    ├── photo-moi.jpg
    ├── photo-contact.jpg
    └── projets/
        ├── coeurious.png
        ├── jeu-textuel.png
        ├── quiz-stem.png
        ├── sonometre.png
        ├── dashboard.png
        ├── bibliotheque.png
        └── evenements.png
```

Les images ne sont pas fournies avec le code : il faut les ajouter dans `assets/` avec exactement ces noms. Tant qu'une image est absente, la zone reste vide (portraits) ou affiche une icône (cartes de projets).

## Lancer le site en local

Aucune installation n'est nécessaire : ouvrir `index.html` dans un navigateur suffit.

Pour un serveur local :

```bash
python -m http.server 8000
```

Puis aller sur http://localhost:8000.
