# Portfolio — Alexandre Thérond

Portfolio personnel consacré au développement web et logiciel, à l’automatisation et à la conception d’outils numériques.

**[Consulter le portfolio](https://alextnr.github.io/)** · [Profil GitHub](https://github.com/AlexTnr)

## Réalisations

| Projet | Description |
| --- | --- |
| **OptimT** | Génération automatisée Word, Excel, ODT et PDF à partir de données CSV et de packs de modèles personnalisables. |
| **Annuaire2.0** | Annuaire autonome avec recherche, filtres avancés, gestion des contacts et publication HTML depuis une administration séparée. |
| **SuiviMateriel** | Suivi du matériel avec assistants WPF, fiches Excel, historique, statistiques et publication HTML autonome. |
| **DiagTelio** | Assistant de diagnostic téléphonique pas à pas et préparation de signalements techniques. |
| **AffichageDynamique** | Diffusion multi-écrans, studio de composition, appairage, supervision, programmation et contenus interactifs (fonctionnalités avancées en qualification). |
| **Taxation** | Collecte et analyse des journaux d’appels, statistiques multisociétés, supervision, audit et exports CSV ; profil de collecte à valider. |
| **MaTournéeSP** — projet phare (préproduction) | Plateforme full-stack multi-amicales et PWA : cartographie IGN/BAN, tournées, dons, trésorerie, profils et super-administration. |

Les projets sont présentés sans lien vers les dépôts privés ni divulgation de données professionnelles.

### Projet phare : MaTournéeSP

Née d’un besoin lié à mon engagement comme sapeur-pompier volontaire, MaTournéeSP (anciennement CalendrierPompier) est une plateforme collaborative pour les tournées de calendriers. Elle associe PHP, MariaDB, JavaScript, Leaflet, PWA, API géographiques IGN/BAN, IndexedDB et Sodium. Son évolution multi-amicales repose sur des bases et comptes SQL dédiés par association et une super-administration distincte. Elle intègre quatre profils métier (administrateur, président, trésorier et SPV), la gestion des secteurs et des dons, la synchronisation différée sur mobile, les bilans financiers et la supervision applicative et plateforme. L’isolation et la recette complète restent à valider avant production ; le stockage hors connexion mobile ne bénéficie pas d’un chiffrement applicatif.

## Compétences techniques

- **Développement :** C#, .NET, PHP, JavaScript, HTML5, CSS3, SQL.
- **Automatisation :** PowerShell, VBScript, Python (notamment pour Taxation).
- **Systèmes et outils :** Windows, Linux, Git, Active Directory, Autopsy.

## Fonctionnalités du portfolio

- Interface responsive et thème clair/sombre.
- Portrait professionnel et favicon.
- Badges de compétences compacts.
- Fiches projets détaillées accessibles depuis les cartes de présentation.
- Présentation personnelle et centres d’intérêt : course à pied, trail et engagement comme sapeur-pompier volontaire.

## Architecture

Le portfolio est un site statique autonome, sans dépendance externe ni étape de compilation.

```text
.
├── index.html    # Structure, styles, scripts et ressources intégrées
└── README.md     # Présentation et documentation
```

Le portrait est intégré directement au fichier HTML.

## Développement local

```bash
git clone https://github.com/AlexTnr/alextnr.github.io.git
cd alextnr.github.io
```

Ouvrir ensuite `index.html` dans un navigateur. Aucun serveur ni gestionnaire de paquets n’est nécessaire.

## Maintenance

Pour ajouter une réalisation, modifier la grille des projets dans `index.html` puis compléter le tableau JavaScript `projectData`. Veiller à faire correspondre l’attribut `data-project` de la carte à l’index de sa fiche détaillée. MaTournéeSP conserve son index 6 malgré sa mise en avant en tête de grille ; ses fonctionnalités sont représentées par des paires titre/description et son étude de cas est affichée uniquement dans sa fiche.

Mettre également à jour la liste des réalisations dans ce README.

## Publication

Le site est publié avec GitHub Pages depuis la branche `main`, à la racine du dépôt.

Configuration : **Settings → Pages → Deploy from a branch → main → / (root)**.

## Auteur

Alexandre Thérond — [GitHub](https://github.com/AlexTnr).
