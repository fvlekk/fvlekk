[Back to the profile](../README.en.md)

<img src="../assets/en/bizz.svg" width="410" alt="Bizz: running a shop that sells on live video">

# Bizz

Bizz helps shops that sell during TikTok and Instagram lives run their orders, stock, deliveries and money in one place. I designed and built it alone. It is in production.

<sub>The code is private: this page presents the product. The shops, customers and amounts shown are fictional.</sub>

![Dashboard](../assets/captures/bizz-tableau-de-bord.jpg)

## The problem

During a live, customers call in and the seller writes orders down by hand, fast. Payment happens on delivery: every refused parcel costs fees and blocks stock for days. Orders, stock, drivers and money were tracked in different places.

## What Bizz does

| | |
|---|---|
| **During the live** | An entry screen to record an order in a few seconds |
| **Orders** | Full tracking, from the order to delivery, return or exchange |
| **Stock** | Products by size and colour, never below zero |
| **Delivery** | The shop's own drivers, with their own screen, and carriers |
| **Finances** | Every delivered sale is counted, every return is reversed exactly |
| **Customers** | A reliability score, to spot risky parcels before shipping |

The interface is in French and Arabic, and adapts to phones.

![Stock by product](../assets/captures/bizz-produits.jpg)

![Shop finances](../assets/captures/bizz-finance.jpg)

## Reliability

Once Bizz was live, I audited it as if I had not written it: 21 issues found, all fixed. Each one has its own test scenario, so it does not come back.

## Technologies

`React` `Node.js` `Fastify` `Prisma` `PostgreSQL`
