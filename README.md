# DATARUN

**Ton rêve a un plan.** DATARUN est une application web gratuite qui prépare les coureurs de trail à leur course. Elle mesure le niveau du coureur dans ses sorties, lit le tracé de sa course et calcule un programme adapté aux deux.

**En ligne : [dubois.alwaysdata.net](https://dubois.alwaysdata.net)**

![Accueil du site DATARUN](images/site-accueil.jpg)

> Ce dépôt présente le projet. Le code source est dans un dépôt privé.

## Sommaire

- [Le projet](#le-projet)
- [Ce que fait l'appli](#ce-que-fait-lappli)
- [Le site](#le-site)
- [Langages et technologies](#langages-et-technologies)
- [Architecture](#architecture)
- [Le moteur d'entraînement](#le-moteur-dentraînement)
- [Sécurité et vie privée](#sécurité-et-vie-privée)
- [Tests et mise en ligne](#tests-et-mise-en-ligne)
- [Comment je l'ai construit](#comment-je-lai-construit)
- [Limites](#limites)

## Le projet

Beaucoup de plans d'entraînement sont les mêmes pour tout le monde. Or un trail de 40 km presque plat et un trail de 40 km avec 2 600 m de montée ne se préparent pas pareil, et deux coureurs n'ont pas les mêmes points faibles.

DATARUN répond à trois questions :

1. **Où en es-tu ?** Ton niveau est mesuré dans tes sorties et tes courses passées.
2. **Que demande ta course ?** Le tracé GPX donne les montées, les descentes et le temps probable.
3. **Que faire aujourd'hui ?** Le plan travaille l'écart entre les deux, séance par séance.

L'appli est gratuite, sans abonnement ni publicité.

## Ce que fait l'appli

<p align="center">
  <img src="images/niveau.webp" width="200" alt="Niveau mesuré du coureur">
  <img src="images/face-a-la-course.webp" width="200" alt="Écart entre le coureur et sa course">
  <img src="images/seance.webp" width="200" alt="Détail d'une séance de montées">
  <img src="images/plan-de-course.webp" width="200" alt="Plan de course avec temps de passage">
</p>

<p align="center"><em>Le niveau, l'écart avec la course, une séance, le plan de course.</em></p>

### Mesurer le niveau
- Import des sorties en **GPX** ou **FIT**, analysées point par point.
- Vitesse de montée, aisance en descente, meilleurs efforts de 5 à 60 minutes, dérive cardiaque, volume et dénivelé par semaine.
- Chaque chiffre indique d'où il vient : mesuré dans les sorties, calculé depuis une course, ou déclaré par le coureur.

### Construire le plan
- Un démarrage guidé : profil, objectif, courses passées, semaine type, matériel.
- Un plan de 4 à 30 semaines, organisé en cycles, avec des semaines plus légères et une baisse du volume avant la course.
- Des séances détaillées étape par étape, avec l'effort ressenti et la zone de fréquence cardiaque.
- Un « pourquoi » pour chaque séance, et un glossaire pour les mots techniques.

### S'adapter au quotidien
- Une séance ratée est replacée.
- Le **point du matin** (sommeil, récupération, douleur) peut alléger la journée.
- Chaque changement est noté dans un journal et peut être annulé.

### Préparer le jour J
- Un temps prédit avec sa fourchette.
- Un **plan de course** : heure de passage, effort et conseils pour chaque montée et chaque descente.
- Un tableau de bord : forme, fatigue, fraîcheur, charge et évolution de la prédiction.

### Au poignet et sur le téléphone
- Échange avec **intervals.icu** : les sorties arrivent, les séances partent vers la montre.
- Application installable (**PWA**), consultable hors ligne.
- Rappels les jours de séance, par notification.

## Le site

Le site présente la méthode, les programmes et les parcours, avec une page pour huit courses connues, comme l'UTMB, la SaintéLyon ou le Grand Trail des Templiers.

Il permet aussi d'**analyser un GPX sans créer de compte** : distance, dénivelé, liste des montées et temps estimé. Le calcul se fait dans le navigateur, le fichier n'est jamais envoyé.

![Analyse d'un tracé GPX dans le navigateur](images/site-analyse-gpx.jpg)

## Langages et technologies

Répartition du code, calculée par GitHub :

| Langage | Part | À quoi il sert |
|---|---|---|
| **Python** | 48 % | L'API, le moteur d'entraînement, la lecture des fichiers GPX et FIT, les tests du serveur |
| **TypeScript** | 31 % | L'appli React : écrans, navigation, graphiques, mode hors ligne |
| **CSS** | 11 % | Le design du site et de l'appli, écrit à la main, sans bibliothèque de composants |
| **HTML** | 7 % | Les pages du site, assemblées à partir de morceaux réutilisables |
| **JavaScript** | 3 % | L'analyse GPX dans le navigateur et les outils de mise en ligne |

S'y ajoutent un peu de Shell pour l'installation sur le serveur et le SQL, généré par SQLAlchemy.

| Partie | Outils | Rôle |
|---|---|---|
| **Appli** | React 19, React Router, Vite | Interface découpée en composants et par fonctionnalité |
| | vite-plugin-pwa | Installation sur le téléphone et mode hors ligne |
| **API** | FastAPI, Uvicorn | Routes web entre l'appli et le serveur |
| | Pydantic | Contrôle de toutes les données reçues |
| | SQLAlchemy, Alembic | Accès à la base et évolution de sa structure |
| | gpxpy, fitdecode | Lecture des fichiers GPX et FIT |
| | pywebpush | Notifications |
| **Site** | Vite, Handlebars | Pages statiques légères, sans framework |
| **Données** | PostgreSQL, SQLite | PostgreSQL en ligne, SQLite en local |
| **Sécurité** | argon2, cryptography, pip-audit | Mots de passe, chiffrement, contrôle des dépendances |
| **Qualité** | pytest, Vitest, Testing Library, ESLint | Tests et vérification du code |
| **Hébergement** | alwaysdata | Hébergeur français |

## Architecture

Un seul programme sert le site, l'appli et l'API, à une seule adresse.

```mermaid
flowchart LR
    V([Visiteur]) --> S[Site<br/>HTML, CSS, JavaScript]
    C([Coureur]) --> A[Appli<br/>React, TypeScript]
    A <--> R[API<br/>FastAPI]
    R --> L[Services<br/>règles de l'appli]
    L --> M[Moteur d'entraînement<br/>Python pur]
    L <--> B[(PostgreSQL)]
    L <--> I[intervals.icu]
    I <--> W([Montre])
```

Le serveur est rangé en couches :

- **Routes** : elles reçoivent les demandes et renvoient les réponses.
- **Services** : ils contiennent les règles de l'appli, sans code web.
- **Moteur** : il fait les calculs, sans web ni base de données. On peut donc le tester seul.
- **Modèles** : ils décrivent les données enregistrées.

## Le moteur d'entraînement

C'est le cœur du projet. Il n'utilise pas d'IA : ce sont des règles écrites en Python, inspirées de méthodes d'entraînement connues, donc chaque décision peut s'expliquer.

```mermaid
flowchart LR
    S[Sorties et courses passées] --> F[Fiche de niveau]
    G[Tracé GPX de la course] --> E[Exigences de la course]
    F --> D[Écarts et priorités]
    E --> D
    D --> P[Plan semaine par semaine]
    P --> K{Garde-fous respectés ?}
    K -- non --> P
    K -- oui --> J[Plan final et plan de course]
```

- **Kilomètre-effort** : 100 m de montée comptent comme 1 km de plus, pour comparer des parcours différents.
- **Prédiction du temps** : formule de Riegel, corrigée pour le relief et les très longues courses. Les courses récentes comptent davantage.
- **Détection des montées** : le moteur repère le vrai pied et le vrai sommet, sans compter le faux plat autour.
- **Charge d'entraînement** : durée × effort ressenti, suivie dans le temps pour estimer forme et fatigue.
- **Garde-fous** : ils limitent la hausse du volume et n'enchaînent jamais deux séances intenses. Si le plan ne les respecte pas, il est corrigé puis revérifié.

## Sécurité et vie privée

Une appli d'entraînement manipule des données de santé. J'ai donc cherché à en garder le moins possible et à bien protéger le reste.

- Mots de passe hachés avec **argon2**, et refus des mots de passe trop courants.
- Données de santé **chiffrées** dans la base.
- Accord séparé pour les données de santé, retirable à tout moment.
- **Position GPS jamais gardée** : seul le profil d'altitude l'est.
- Protection contre les essais de connexion en série et les requêtes venues d'un autre site.
- Chaque coureur peut télécharger ses données ou supprimer son compte.
- Aucun outil de mesure d'audience, aucune publicité.

## Tests et mise en ligne

- **Plus de 1 000 tests** automatiques sur le moteur, l'API, l'appli et le site.
- Des **coureurs virtuels** : le moteur génère des plans pour des profils variés, et les tests vérifient que les garde-fous sont respectés.
- L'analyse GPX existe en Python et en JavaScript : un test vérifie que les deux donnent les mêmes chiffres.
- Une vérification automatique se lance avant chaque commit.
- Une commande lance les tests, construit le projet et l'envoie sur le serveur.

## Comment je l'ai construit

1. **Le design** : logo, couleurs, typographies (Archivo et DM Mono) et maquettes de tous les écrans avant d'écrire le code.
2. **Le site**, puis **l'appli** écran par écran, reliée à l'API.
3. **Le moteur d'entraînement**, développé et testé à part.
4. **Les imports et les ajustements** : GPX, FIT, intervals.icu, point du matin.
5. **La sécurité**, puis la mise en ligne.

J'ai développé avec l'aide de Claude Code : je décide des fonctions et du design, je relis et je valide chaque commit.

## Limites

- Les seuils du moteur sont des repères, à affiner avec de vrais coureurs.
- Les temps prédits sont des estimations.
- DATARUN ne remplace pas un avis médical.

## Auteur

**Jordan Dubois**, étudiant en développement web et IA à l'Efrei Paris.
[LinkedIn](https://www.linkedin.com/in/jordan-duboisdev) · [GitHub](https://github.com/jordandubois94-ux)

<sub>Photos du site : Pexels. DATARUN n'est lié à aucune des courses citées ; leurs noms appartiennent à leurs organisateurs.</sub>
