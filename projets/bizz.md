[Retour au profil](../README.md)

<img src="../assets/fr/bizz.svg" width="410" alt="Bizz : gérer une boutique qui vend en live">

# Bizz

Bizz aide les boutiques qui vendent en live sur TikTok et Instagram à gérer leurs commandes, leur stock, leurs livraisons et leur argent au même endroit. Je l'ai conçu et développé seul. Il est en production.

<sub>Le code est privé : cette page présente le produit. Les boutiques, clients et montants affichés sont fictifs.</sub>

![Tableau de bord](../assets/captures/bizz-tableau-de-bord.jpg)

## Le problème

Pendant un live, les clientes appellent et la vendeuse note les commandes à la main, vite. Le paiement se fait à la livraison : chaque colis refusé coûte des frais et bloque du stock pendant des jours. Commandes, stock, livreurs et argent étaient suivis à des endroits différents.

## Ce que fait Bizz

| | |
|---|---|
| **Pendant le live** | Un écran de saisie pour enregistrer une commande en quelques secondes |
| **Commandes** | Le suivi complet, de la commande à la livraison, au retour ou à l'échange |
| **Stock** | Les produits par taille et par couleur, sans jamais passer sous zéro |
| **Livraison** | Les livreurs de la boutique, avec leur propre écran, et les transporteurs |
| **Finances** | Chaque vente livrée est comptée, chaque retour est annulé au centime près |
| **Clients** | Un score de fiabilité, pour repérer les colis à risque avant l'envoi |

L'interface existe en français et en arabe, et s'adapte au téléphone.

![Stock par produit](../assets/captures/bizz-produits.jpg)

![Finances de la boutique](../assets/captures/bizz-finance.jpg)

## Fiabilité

Une fois Bizz en service, je l'ai audité comme si je ne l'avais pas écrit : 21 problèmes trouvés, tous corrigés. Chacun a son scénario de test, pour qu'il ne revienne pas.

## Technologies

`React` `Node.js` `Fastify` `Prisma` `PostgreSQL`
