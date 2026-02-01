# CLAUDE.md

## Apercu du projet

Depot de templates HTML pour les newsletters (bulletins) OOBLIK. Contenu axe sur l'ecosysteme WooCommerce : tips, snippets, tutoriels et ressources.

## Structure

```
bulletins-ooblik/
├── bulletin-model.html      # Template principal du bulletin
├── recherche-template.html  # Template recherche/ressources
├── citations.md             # Citations inspirantes
├── assets/                  # Logos et images
│   ├── bulletins-ooblik.png
│   └── bulletins-ooblik-600.png
├── README.md
└── CLAUDE.md
```

## Conventions

- **Langue** : contenu en francais, references techniques parfois en anglais
- **Police** : Cabin (Google Fonts) - standardisee sur tous les templates
- **Couleurs** : blanc (#ffffff), rouge (#f50000), dore (#f59f00)
- **Largeur max** : 600px pour les emails, responsive jusqu'a 320px

## Contraintes techniques des templates email

- Utiliser des layouts base sur des tables (`<table>`) et non flexbox/grid
- Inclure les styles en inline pour la compatibilite Gmail
- Ajouter les commentaires conditionnels MSO (`<!--[if mso]>`) pour Outlook
- Tester avec les proprietes VML pour les arriere-plans dans Outlook
- Utiliser des media queries pour le responsive (breakpoint a 570px)
- Toujours inclure des fallbacks de polices systeme (sans-serif)

## Pas de build

Projet statique, pas de dependances ni de processus de build. Les fichiers HTML sont directement utilisables.
