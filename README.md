<a href="https://falek.vercel.app"><img src="assets/fr/hero.svg" width="100%" alt="Falek Sehili, développeur full-stack, data et IA"></a>

<p>
<a href="https://falek.vercel.app"><img src="assets/fr/nav-1.svg" height="44" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/falek-mahdi-sehili-b22811254/"><img src="assets/fr/nav-2.svg" height="44" alt="LinkedIn"></a>
<a href="mailto:falek.sehili@gmail.com"><img src="assets/fr/nav-3.svg" height="44" alt="M’écrire"></a>
<a href="README.en.md"><img src="assets/fr/nav-4.svg" height="44" alt="English"></a>
</p>

Je pars d'un besoin réel, je construis la solution, puis j'analyse les données qu'elle produit.

## Projets

Le métier Jacquard tissait déjà ses motifs à partir de cartes perforées : du code, bien avant l'ordinateur. Ici, chaque tissu est tissé avec les données d'un projet. Clique dessus pour l'ouvrir.

<a href="https://detection-faux-conseiller.onrender.com"><img src="assets/fr/fraude.svg" width="100%" alt="Fraude bancaire : repérer le virement dicté par un faux conseiller"></a>

<p align="center">
<a href="projets/bizz.md"><img src="assets/fr/bizz.svg" width="410" alt="Bizz : gérer une boutique qui vend en live"></a>
<a href="https://github.com/fvlekk/pli"><img src="assets/fr/pli.svg" width="410" alt="Pli : un courrier administratif devient une échéance"></a>
</p>

<p align="center">
<a href="https://kmauto45.fr"><img src="assets/fr/km.svg" width="410" alt="KM Auto : le site d'un dépanneur à Orléans"></a>
<a href="https://github.com/fvlekk/ecom-order-analytics"><img src="assets/fr/ana.svg" width="410" alt="Order Analytics : prédire les commandes en retard"></a>
</p>

<p align="center">
<a href="https://github.com/fvlekk/master-cssd/tree/tp-accidents/data-science/tp-accidents"><img src="assets/fr/acc.svg" width="410" alt="Accidents 2024 : estimer la gravité d'un accident"></a>
<a href="https://github.com/fvlekk/itineraire-perpignan"><img src="assets/fr/bus.svg" width="410" alt="Itinéraires : le trajet en bus avec le moins de changements"></a>
</p>

## Dans le détail

<details>
<summary><b>Fraude bancaire</b>, trouver une opération sur mille</summary>
<br>

Un faux conseiller appelle un client et le pousse à virer lui-même son argent. Le projet construit toute la chaîne qu'il faudrait à une banque pour le repérer, du journal d'événements à l'API qui donne l'alerte.

| À l'essai sur 910 000 opérations | Fraudes trouvées | Euros volés bloqués |
|---|---|---|
| Règle bancaire écrite à la main | 57 % | 61 % |
| Gradient boosting | **99 %** | **97 %** |

Les données sont simulées, car aucune banque ne publie les siennes. L'essai compte 51 victimes : c'est l'écart entre les méthodes qui compte, plus que les chiffres exacts.

Projet de groupe de master. Ma part : le modèle et l'API.

<img src="assets/captures/fraude.jpg" width="100%" alt="La démo signale un virement guidé par téléphone">

`Spark` `scikit-learn` `MLflow` `FastAPI` `Docker` `Power BI` | [Essayer la démo](https://detection-faux-conseiller.onrender.com) (une minute pour démarrer)

</details>

<details>
<summary><b>Bizz</b>, un logiciel utilisé tous les jours</summary>
<br>

Pendant un live, la vendeuse saisit les commandes à la main, vite. Le paiement se fait à la livraison, donc chaque colis refusé coûte des frais et bloque du stock.

Bizz réunit la saisie rapide, le stock, les livraisons et les finances, en français et en arabe. Une fois l'application en service, je l'ai auditée : 21 problèmes trouvés, tous corrigés, chacun avec son scénario de test.

<img src="assets/captures/bizz-tableau-de-bord.jpg" width="49%" alt="Tableau de bord de Bizz"> <img src="assets/captures/bizz-produits.jpg" width="49%" alt="Stock dans Bizz">

<sub>Boutique et montants fictifs.</sub>

`React` `Node.js` `Fastify` `Prisma` `PostgreSQL` | [Voir la présentation](projets/bizz.md) (code privé)

</details>

<details>
<summary><b>Pli</b>, une IA mesurée avant d'être utilisée</summary>
<br>

Un avis d'impôt ou une amende cache souvent une date. On prend le courrier en photo, Pli propose l'action, la date et le montant, et l'utilisateur vérifie avant d'enregistrer.

L'erreur la plus grave est une échéance trop tardive que rien ne signale. C'est donc elle que je mesure, sur 51 courriers fictifs, dont certains tentent une injection de prompt.

| Sur 15 courriers jamais vus | Bien lus | Erreurs silencieuses |
|---|---|---|
| Règles, sans IA | 7 | 1 |
| Claude Opus | **15** | **0** |

<img src="assets/captures/pli-accueil.png" width="200" alt="Liste des échéances"> <img src="assets/captures/pli-verification.png" width="200" alt="Vérification avant enregistrement">

`Flutter` `FastAPI` `Firestore` `Claude` | [Essayer la démo](https://pli-demo.vercel.app) | [Voir le code](https://github.com/fvlekk/pli)

</details>

<details>
<summary><b>KM Auto</b>, un site fait pour être trouvé</summary>
<br>

Quand une voiture tombe en panne, on cherche un dépanneur sur son téléphone et on appelle le premier. Le site est donc pensé pour le référencement local et pour l'appel en un geste.

Toutes les pages sont générées à l'avance, sans base de données. La carte des communes est dessinée par le site, à partir d'OpenStreetMap.

<img src="assets/captures/km-auto.jpg" width="100%" alt="Page d'accueil de KM Auto">

`Next.js` `TypeScript` `Tailwind CSS` | [Voir le site](https://kmauto45.fr) (code privé)

</details>

<details>
<summary><b>Order Analytics</b>, quand une règle simple bat le machine learning</summary>
<br>

Sur 96 000 commandes brésiliennes, une règle d'une ligne trouve 50 % des retards en ne vérifiant que 20 % des commandes. Le meilleur modèle en trouve 40 %.

Vers mai 2018, le taux de retard a chuté et les signaux se sont inversés. Les modèles avaient appris l'ancien régime. Le suivi de dérive du projet repère cette rupture tout seul.

`Python` `scikit-learn` `Power BI` | [Voir le code](https://github.com/fvlekk/ecom-order-analytics)

</details>

<details>
<summary><b>Accidents 2024</b>, un bon score et sa limite</summary>
<br>

Sur 54 402 accidents en données ouvertes, le modèle détecte 82 % des accidents graves du jeu de test, avec 59,6 % de précision. À Paris, il n'en détecte que 2 % : il ne doit pas servir tel quel à répartir les secours, et le projet le dit.

<img src="assets/captures/accidents-regions.png" width="560" alt="Rappel et précision du modèle par région">

`Python` `scikit-learn` `PySpark` | [Voir le travail](https://github.com/fvlekk/master-cssd/tree/tp-accidents/data-science/tp-accidents)

</details>

<details>
<summary><b>Itinéraires</b>, un moteur de recherche en C++</summary>
<br>

Les données du réseau de Perpignan deviennent un graphe de 574 arrêts. Une file de priorité explore d'abord les trajets avec le moins de changements de ligne. On peut imposer ou éviter des arrêts.

`C++17` `SQLite` `GTFS` | [Voir le code](https://github.com/fvlekk/itineraire-perpignan)

</details>

## Autres étoffes

<p align="center">
<a href="https://github.com/fvlekk/cryptoshell"><img src="assets/tissus/cryptoshell.svg" width="270" alt="cryptoshell"></a>
<a href="https://github.com/fvlekk/processeur"><img src="assets/tissus/processeur.svg" width="270" alt="processeur"></a>
<a href="https://github.com/fvlekk/molecule-ar"><img src="assets/tissus/molecule-ar.svg" width="270" alt="molecule-ar"></a>
<a href="https://github.com/fvlekk/Carcassonne"><img src="assets/tissus/Carcassonne.svg" width="270" alt="Carcassonne"></a>
<a href="https://github.com/fvlekk/Ship-Battle"><img src="assets/tissus/Ship-Battle.svg" width="270" alt="Ship-Battle"></a>
<a href="https://github.com/fvlekk/Uvibes"><img src="assets/tissus/Uvibes.svg" width="270" alt="Uvibes"></a>
</p>

<details>
<summary><b>Lire ces motifs</b>, un projet par tissu</summary>
<br>

| Projet | Ce que c'est | Ce que montre le tissu |
|---|---|---|
| [cryptoshell](https://github.com/fvlekk/cryptoshell) | TP de licence : cycle d'un ransomware, détection et restauration | Le résultat d'un XOR, l'opération que le projet utilise |
| [processeur](https://github.com/fvlekk/processeur) | Processeur RISC-V 32 bits | La table de vérité de son unité de contrôle |
| [molecule-ar](https://github.com/fvlekk/molecule-ar) | Des molécules en réalité augmentée, dans le navigateur | Un vrai QR code : scanne-le |
| [Carcassonne](https://github.com/fvlekk/Carcassonne) | Le jeu de plateau dans le terminal, en C | 64 des 72 tuiles du jeu |
| [Ship-Battle](https://github.com/fvlekk/Ship-Battle) | Bataille navale contre une IA, en C++ | La grille d'une partie |
| [Uvibes](https://github.com/fvlekk/Uvibes) | Page d'accueil animée, en Next.js | Les vagues de son fond animé |

</details>

<details>
<summary><b>Concepts de sites</b>, quatre refontes non officielles</summary>
<br>

Des propositions personnelles, sans lien avec les entreprises, en français et en arabe : [Djezzy](https://djezzy-concept-falek.vercel.app), [Sonelgaz](https://sonelgaz-concept-falek.vercel.app), [Cosider](https://cosider-concept-falek.vercel.app/fr/), [Cevital](https://cevital-concept-falek.vercel.app).

</details>

<details>
<summary><b>Mes outils</b>, langages, data, applications</summary>
<br>

| | |
|---|---|
| Langages | Python, SQL, JavaScript, TypeScript, C, C++, Java, Bash, Dart |
| Data | scikit-learn, Spark, MLflow, Hive, Power BI, PostgreSQL, Oracle |
| Applications | React, Next.js, Node.js, Fastify, FastAPI, Flutter, Prisma, Firebase, Docker |

</details>
