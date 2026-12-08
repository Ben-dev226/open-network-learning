# Contributing to Open Network Learning

Merci de votre intérêt pour Open Network Learning !

Open Network Learning est un projet communautaire consacré à l'apprentissage des réseaux informatiques, à la pratique technique et au partage de connaissances en français.

Toute contribution constructive est la bienvenue, qu'elle provienne d'un débutant, d'un étudiant, d'un administrateur réseau ou d'un professionnel.

Ce document présente les principes et les règles à respecter pour contribuer au projet.

---

## 1. Types de contributions

Plusieurs formes de contributions sont possibles.

### Documentation pédagogique

- Rédaction de cours et de fiches techniques.
- Amélioration des explications existantes.
- Correction des erreurs techniques ou linguistiques.
- Ajout d'exemples concrets et d'illustrations.

### Travaux pratiques (Labs)

- Création de nouveaux laboratoires.
- Amélioration de laboratoires existants.
- Ajout de configurations et de fichiers de simulation.
- Documentation des résultats et des difficultés rencontrées.

### Ressources techniques

- Schémas de topologies réseau.
- Scripts et outils pédagogiques.
- Exemples de configurations.
- Références documentaires fiables.

### Traduction et accessibilité

- Traduction de ressources.
- Simplification d'explications complexes.
- Amélioration de la lisibilité des documents.

---

## 2. Principes fondamentaux

Toute contribution doit respecter les principes suivants :

**Exactitude technique**

Les informations publiées doivent être techniquement correctes. Les affirmations incertaines doivent être signalées et, lorsque cela est possible, accompagnées de références.

**Clarté pédagogique**

Les contenus doivent être compréhensibles par leur public cible. Les notions complexes doivent être expliquées progressivement.

**Reproductibilité**

Les manipulations doivent être suffisamment documentées pour qu'une autre personne puisse les reproduire dans des conditions similaires.


**Respect**

Les échanges doivent rester constructifs et respectueux, indépendamment du niveau d'expérience des participants.

---

## 3. Organisation des contributions

Le dépôt distingue deux catégories principales :

- `01-fundamentals/` à `06-network-security/` : documentation théorique et pédagogique.
- `labs/` : expérimentations pratiques et travaux dirigés.

Un laboratoire doit être placé dans le sous-répertoire correspondant à son domaine technique.

Exemple :

```text
labs/
└── network-services/
    └── dhcp/
        └── lab-01-dhcp-discovery/
            ├── README.md
            ├── topology.png
            └── configs/
```

La documentation générale d'un protocole doit rester dans son répertoire pédagogique respectif.

---

## 4. Structure recommandée d'un laboratoire

Chaque laboratoire doit comporter un fichier `README.md` présentant au minimum :

| Élément | Description |
|---|---|
| Titre | Nom du laboratoire |
| Objectif | Compétences visées |
| Prérequis | Connaissances nécessaires |
| Environnement | Matériel, logiciels et versions |
| Topologie | Architecture du réseau étudié |
| Procédure | Étapes de réalisation |
| Vérification | Commandes et méthodes de contrôle |
| Résultats | Observations et résultats obtenus |
| Conclusion | Enseignements tirés |

Les fichiers de configuration, captures et schémas doivent être ajoutés lorsque cela est pertinent.

---

## 5. Conventions de rédaction

Afin de conserver une documentation homogène :

- La langue principale est le français.
- Les termes techniques anglais sont conservés lorsqu'ils correspondent aux appellations usuelles.
- Les commandes doivent être présentées dans des blocs de code.
- Les explications doivent accompagner les commandes importantes.
- Les captures d'écran doivent être lisibles et contextualisées.
- Les références externes doivent être mentionnées.
- Les titres et noms de fichiers doivent rester explicites.

Les noms de fichiers et de répertoires privilégient les minuscules et les tirets.

Exemple : `dhcp-server-configuration.md`.

---

## 6. Comment proposer une contribution ?

Les contributions peuvent être proposées au moyen d'une Pull Request (PR).

### Étapes recommandées

1. Forker le dépôt.
2. Créer une branche dédiée à la contribution.
3. Effectuer les modifications.
4. Vérifier la cohérence et l'exactitude du contenu.
5. Soumettre une Pull Request avec une description claire.

Exemple de nom de branche :

```text
docs/dhcp-fundamentals
lab/dhcp-relay
fix/ipv4-subnetting
```

Une Pull Request doit expliquer :

- Ce qui a été ajouté ou modifié.
- Pourquoi cette modification est utile.
- Les éventuels outils et environnements utilisés.
- Les vérifications effectuées.

Les modifications importantes ou susceptibles de changer l'organisation du projet peuvent faire l'objet d'une discussion préalable dans les Issues.

---

## 7. Sécurité et responsabilité

Open Network Learning est un projet pédagogique. Les expérimentations doivent être réalisées dans des environnements contrôlés ou sur des infrastructures pour lesquelles une autorisation explicite a été obtenue.

Il est interdit de publier :

- Des identifiants ou mots de passe.
- Des clés privées ou jetons d'accès.
- Des configurations contenant des informations confidentielles.
- Des données personnelles obtenues sans autorisation.
- Des informations sensibles sur des infrastructures tierces.

Les exemples de configuration doivent utiliser des données fictives ou des environnements de laboratoire.

---

## 8. Licences et propriété intellectuelle

En soumettant une contribution, vous confirmez disposer des droits nécessaires pour la partager.

Les contributions originales sont publiées sous les licences correspondant à leur catégorie :

- Documentation pédagogique et schémas originaux : **CC BY-SA 4.0**.
- Code source et scripts : **MIT License**.

Les ressources tierces doivent conserver leurs conditions de licence et être correctement attribuées.

Ne soumettez pas de contenu dont la redistribution n'est pas autorisée.

---

## 9. Reconnaissance des contributeurs

Les contributions acceptées peuvent être reconnues dans l'historique Git du projet et, selon leur importance, dans un fichier dédié aux contributeurs.

La qualité d'une contribution est évaluée sur son utilité, sa fiabilité et sa clarté, et non sur le niveau d'expérience de son auteur.

---

## 10. Esprit du projet

Open Network Learning repose sur une conviction :

**On n'a pas besoin d'être expert pour partager quelque chose d'utile.**

Apprendre, pratiquer, documenter et partager : c'est l'esprit du projet.

---

*Open Network Learning — Learn. Practice. Document. Share.*
