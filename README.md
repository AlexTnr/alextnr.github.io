# Portfolio — Alexandre Thérond

Portfolio personnel consacré au développement web et logiciel, à l’automatisation et à la conception d’outils numériques.

**[Consulter le portfolio](https://alextnr.github.io/)** · [Profil GitHub](https://github.com/AlexTnr)

## Réalisations

| Projet | Description |
| --- | --- |
| **OptimT** | Génération automatisée de documents Word, Excel et ODT à partir de données CSV et de modèles personnalisables. |
| **Annuaire2.0** | Annuaire téléphonique autonome avec recherche instantanée, import CSV et classement par service. |
| **SuiviMateriel** | Suivi du cycle de traitement du matériel, historique individuel et statistiques de gestion. |
| **DiagTelio** | Assistant de diagnostic téléphonique pas à pas et préparation de signalements techniques. |
| **AffichageDynamique** | Diffusion de contenus sur plusieurs écrans, programmation, administration centralisée, sondages et statistiques. |
| **Taxation** | Collecte et analyse des journaux d’appels, historique, durées et statistiques multisociétés, sans calcul de coût. |
| **CalendrierPompier** — projet phare (en développement) | Application métier full-stack et PWA collaborative pour les amicales de sapeurs-pompiers : cartographie IGN/BAN, tournées, synchronisation différée, trésorerie, sécurité et supervision. |

Les projets sont présentés sans lien vers les dépôts privés ni divulgation de données professionnelles.

### Projet phare : CalendrierPompier

Né d’un besoin lié à mon engagement comme sapeur-pompier volontaire, ce projet associe PHP, MariaDB, JavaScript, Leaflet, PWA, API géographiques IGN/BAN et Sodium. La fiche du portfolio présente six axes fonctionnels, les défis techniques et les solutions développées : saisie hors connexion après chargement de la campagne, synchronisation différentielle, contrôle de concurrence, chiffrement des identités des comptes, gestion financière et supervision applicative. Le projet reste en développement ; sa recette complète en conditions réelles reste à valider.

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

Pour ajouter une réalisation, modifier la grille des projets dans `index.html` puis compléter le tableau JavaScript `projectData`. Veiller à faire correspondre l’attribut `data-project` de la carte à l’index de sa fiche détaillée. CalendrierPompier conserve son index 6 malgré sa mise en avant en tête de grille ; ses fonctionnalités sont représentées par des paires titre/description et son étude de cas est affichée uniquement dans sa fiche.

Mettre également à jour la liste des réalisations dans ce README.

## Publication

Le site est publié avec GitHub Pages depuis la branche `main`, à la racine du dépôt.

Configuration : **Settings → Pages → Deploy from a branch → main → / (root)**.

## Auteur

Alexandre Thérond — [GitHub](https://github.com/AlexTnr).
