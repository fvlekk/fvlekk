<a href="https://falek.vercel.app/en/"><img src="assets/en/hero.svg" width="100%" alt="Falek Sehili, full-stack, data and AI developer"></a>

<p>
<a href="https://falek.vercel.app/en/"><img src="assets/en/nav-1.svg" height="44" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/falek-mahdi-sehili-b22811254/"><img src="assets/en/nav-2.svg" height="44" alt="LinkedIn"></a>
<a href="mailto:falek.sehili@gmail.com"><img src="assets/en/nav-3.svg" height="44" alt="Email me"></a>
<a href="README.md"><img src="assets/en/nav-4.svg" height="44" alt="Français"></a>
</p>

I start from a real need, build the solution, then analyse the data it produces.

## Projects

The Jacquard loom already wove its patterns from punched cards: code, long before the computer. Here, each fabric is woven from a project's data. Click one to open it.

<a href="https://detection-faux-conseiller.onrender.com"><img src="assets/en/fraude.svg" width="100%" alt="Bank fraud: catching the transfer dictated by a fake advisor"></a>

<p align="center">
<a href="projets/bizz.en.md"><img src="assets/en/bizz.svg" width="410" alt="Bizz: running a shop that sells on live video"></a>
<a href="https://github.com/fvlekk/pli"><img src="assets/en/pli.svg" width="410" alt="Pli: an administrative letter becomes a deadline"></a>
</p>

<p align="center">
<a href="https://kmauto45.fr"><img src="assets/en/km.svg" width="410" alt="KM Auto: the website of a towing service in Orléans"></a>
<a href="https://github.com/fvlekk/ecom-order-analytics"><img src="assets/en/ana.svg" width="410" alt="Order Analytics: predicting late orders"></a>
</p>

<p align="center">
<a href="https://github.com/fvlekk/master-cssd/tree/tp-accidents/data-science/tp-accidents"><img src="assets/en/acc.svg" width="410" alt="Accidents 2024: judging the severity of an accident"></a>
<a href="https://github.com/fvlekk/itineraire-perpignan"><img src="assets/en/bus.svg" width="410" alt="Perpignan routes: the bus trip with the fewest changes"></a>
</p>

## In detail

<details>
<summary><b>Bank fraud</b>, finding one operation in a thousand</summary>
<br>

A fake advisor calls a bank client and talks them into moving their own money. The project builds the whole chain a bank would need to catch it, from the event log to the API that raises the alert.

| Tested on 910,000 operations | Frauds found | Stolen euros blocked |
|---|---|---|
| Hand-written bank rule | 57% | 61% |
| Gradient boosting | **99%** | **97%** |

The data is simulated, because no bank publishes its own. The test has 51 victims: the gap between methods matters more than the exact figures.

Master's group project. My part: the model and the API.

<img src="assets/captures/fraude.jpg" width="100%" alt="The demo flags a transfer guided over the phone">

`Spark` `scikit-learn` `MLflow` `FastAPI` `Docker` `Power BI` | [Try the demo](https://detection-faux-conseiller.onrender.com) (takes a minute to wake up)

</details>

<details>
<summary><b>Bizz</b>, software used every day</summary>
<br>

During a live, the seller types orders by hand, fast. Payment happens on delivery, so every refused parcel costs fees and blocks stock.

Bizz brings together fast entry, stock, deliveries and finances, in French and Arabic. Once it was live, I audited it: 21 issues found, all fixed, each with its own test scenario.

<img src="assets/captures/bizz-tableau-de-bord.jpg" width="49%" alt="Bizz dashboard"> <img src="assets/captures/bizz-produits.jpg" width="49%" alt="Stock in Bizz">

<sub>Fictional shop and amounts.</sub>

`React` `Node.js` `Fastify` `Prisma` `PostgreSQL` | [See the presentation](projets/bizz.en.md) (private code)

</details>

<details>
<summary><b>Pli</b>, an AI measured before it is used</summary>
<br>

A tax notice or a fine often hides a date. Take a photo of the letter, Pli suggests the action, the date and the amount, and the user checks before saving.

The worst error is a deadline that is too late and not flagged. So that is what I measure, on 51 synthetic letters, some of which attempt a prompt injection.

| On 15 letters never seen | Read correctly | Silent errors |
|---|---|---|
| Rules, no AI | 7 | 1 |
| Claude Opus | **15** | **0** |

<img src="assets/captures/pli-accueil.png" width="200" alt="Deadline list"> <img src="assets/captures/pli-verification.png" width="200" alt="Check before saving">

`Flutter` `FastAPI` `Firestore` `Claude` | [Try the demo](https://pli-demo.vercel.app) | [See the code](https://github.com/fvlekk/pli)

</details>

<details>
<summary><b>KM Auto</b>, a website made to be found</summary>
<br>

When a car breaks down, people search for a tow truck on their phone and call the first one. So the site is built for local search and for calling in one tap.

Every page is generated in advance, with no database. The map of towns is drawn by the site, from OpenStreetMap.

<img src="assets/captures/km-auto.jpg" width="100%" alt="KM Auto home page">

`Next.js` `TypeScript` `Tailwind CSS` | [Visit the site](https://kmauto45.fr) (private code)

</details>

<details>
<summary><b>Order Analytics</b>, when a simple rule beats machine learning</summary>
<br>

On 96,000 Brazilian orders, a one-line rule finds 50% of late orders while checking only 20% of them. The best model finds 40%.

Around May 2018 the late rate dropped and the signals flipped. The models had learned the old regime. The project's drift monitor catches that break on its own.

`Python` `scikit-learn` `Power BI` | [See the code](https://github.com/fvlekk/ecom-order-analytics)

</details>

<details>
<summary><b>Accidents 2024</b>, a good score and its limit</summary>
<br>

On 54,402 accidents from open data, the model detects 82% of severe accidents in the test set, with 59.6% precision. In Paris it detects only 2% of them: it must not be used as is to allocate rescue teams, and the project says so.

<img src="assets/captures/accidents-regions.png" width="560" alt="Recall and precision of the model by region">

`Python` `scikit-learn` `PySpark` | [See the work](https://github.com/fvlekk/master-cssd/tree/tp-accidents/data-science/tp-accidents)

</details>

<details>
<summary><b>Perpignan routes</b>, a search engine in C++</summary>
<br>

The network's data becomes a graph of 574 stops. A priority queue explores the trips with the fewest line changes first. Stops can be required or avoided.

`C++17` `SQLite` `GTFS` | [See the code](https://github.com/fvlekk/itineraire-perpignan)

</details>

## More fabrics

<p align="center">
<a href="https://github.com/fvlekk/cryptoshell"><img src="assets/tissus/cryptoshell.svg" width="270" alt="cryptoshell"></a>
<a href="https://github.com/fvlekk/processeur"><img src="assets/tissus/processeur.svg" width="270" alt="processeur"></a>
<a href="https://github.com/fvlekk/molecule-ar"><img src="assets/tissus/molecule-ar.svg" width="270" alt="molecule-ar"></a>
<a href="https://github.com/fvlekk/Carcassonne"><img src="assets/tissus/Carcassonne.svg" width="270" alt="Carcassonne"></a>
<a href="https://github.com/fvlekk/Ship-Battle"><img src="assets/tissus/Ship-Battle.svg" width="270" alt="Ship-Battle"></a>
<a href="https://github.com/fvlekk/Uvibes"><img src="assets/tissus/Uvibes.svg" width="270" alt="Uvibes"></a>
</p>

<details>
<summary><b>Read these patterns</b>, one project per fabric</summary>
<br>

| Project | What it is | What the fabric shows |
|---|---|---|
| [cryptoshell](https://github.com/fvlekk/cryptoshell) | Bachelor's lab: life cycle of a ransomware, detection and recovery | The output of XOR, the operation the project uses |
| [processeur](https://github.com/fvlekk/processeur) | 32-bit RISC-V processor | The truth table of its control unit |
| [molecule-ar](https://github.com/fvlekk/molecule-ar) | Molecules in augmented reality, in the browser | A working QR code: scan it |
| [Carcassonne](https://github.com/fvlekk/Carcassonne) | The board game in the terminal, in C | 64 of the 72 game tiles |
| [Ship-Battle](https://github.com/fvlekk/Ship-Battle) | Battleship against an AI, in C++ | The board of a game |
| [Uvibes](https://github.com/fvlekk/Uvibes) | Animated landing page, in Next.js | The waves of its animated background |

</details>

<details>
<summary><b>Website concepts</b>, four unofficial redesigns</summary>
<br>

Personal proposals, not affiliated with the companies, in French and Arabic: [Djezzy](https://djezzy-concept-falek.vercel.app), [Sonelgaz](https://sonelgaz-concept-falek.vercel.app), [Cosider](https://cosider-concept-falek.vercel.app/fr/), [Cevital](https://cevital-concept-falek.vercel.app).

</details>

<details>
<summary><b>My tools</b>, languages, data, applications</summary>
<br>

| | |
|---|---|
| Languages | Python, SQL, JavaScript, TypeScript, C, C++, Java, Bash, Dart |
| Data | scikit-learn, Spark, MLflow, Hive, Power BI, PostgreSQL, Oracle |
| Applications | React, Next.js, Node.js, Fastify, FastAPI, Flutter, Prisma, Firebase, Docker |

</details>
