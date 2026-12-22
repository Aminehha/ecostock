<p align="center">
  <img src="images/banner.svg" alt="EcoStock: never run out, always know your real profit" width="100%">
</p>

<p align="center">
  <b>Stock alerts and real profit for small shops.</b><br>
  In English, French and Arabic.
</p>

<p align="center">
  <a href="https://ecostock-delta.vercel.app"><b>Open the live demo</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/Aminehha/ecostock/issues/new?template=request.yml">Ask for EcoStock</a>
</p>

<p align="center">
  <img src="images/demo.webp" alt="The 3D shelf sells products, then a sale, a sample invoice, the debt book, analytics and the switch to Arabic" width="100%">
</p>

## The problem

You buy 100 packets of coffee for 25,000 DA and sell 50 of them at 320 DA. Money in minus money out says you **lost 9,000 DA**.

You didn't. You earned 70 DA on each packet sold, so your real profit is **3,500 DA**. The other 12,500 DA is still on the shelf.

EcoStock counts it that way for every product, every delivery and every day.

## What it does

<table>
  <tr><td><b>Stock alerts</b></td><td>Empty and low products come first, with how many to buy.</td></tr>
  <tr><td><b>Real profit</b></td><td>On every sale, every product and every day. You see it before you confirm.</td></tr>
  <tr><td><b>Smart advice</b></td><td>What to reorder, what never sells, and what is about to expire.</td></tr>
  <tr><td><b>Returns</b></td><td>Take back all or part of a sale. Stock, profit and debt are corrected together.</td></tr>
  <tr><td><b>Debt book</b></td><td>Put a sale on a customer's name, take payments, and see each person's history.</td></tr>
  <tr><td><b>Expenses</b></td><td>Rent, electricity, transport and salaries come off your profit.</td></tr>
  <tr><td><b>Suppliers</b></td><td>Who sold you each product, at what price, and who is cheapest.</td></tr>
  <tr><td><b>Barcodes</b></td><td>Scan with a phone or laptop camera. Pictures never leave the device.</td></tr>
  <tr><td><b>Three languages</b></td><td>English, French and Arabic. In Arabic the whole layout turns right to left.</td></tr>
</table>

## Screens

<table>
  <tr>
    <td width="50%"><img src="images/home.png" alt="Front page with a 3D shelf of products and a live profit card"><br><b>Home</b>: a 3D shelf that sells. Touch a product to sell it</td>
    <td width="50%"><img src="images/dashboard.png" alt="Dashboard with real profit, sales, alerts and advice"><br><b>Dashboard</b>: profit, alerts and advice</td>
  </tr>
  <tr>
    <td><img src="images/products.png" alt="Product cards with stock bars, prices and profit"><br><b>Products</b>: stock, price and profit of each one</td>
    <td><img src="images/debts.png" alt="Debt book with what each customer owes and their history"><br><b>Debts</b>: who owes what, and why</td>
  </tr>
  <tr>
    <td><img src="images/analytics.png" alt="Analytics with sales and profit per day and best earners"><br><b>Analytics</b>: what earns, day by day</td>
    <td><img src="images/invoice.png" alt="A sample supplier invoice being read line by line"><br><b>Invoice</b>: a sample invoice becomes stock (simulated)</td>
  </tr>
  <tr>
    <td><img src="images/arabic.png" alt="The dashboard in Arabic, laid out right to left"><br><b>Arabic</b>: fully right to left</td>
    <td align="center"><img src="images/phone.png" alt="The dashboard in French on a phone" width="46%"><br><b>Phone</b>: the same shop in your pocket</td>
  </tr>
</table>

## How it compares

InvenTree and Grocy are excellent, much older and much bigger projects. They solve different problems.

| | EcoStock | [InvenTree](https://github.com/inventree/InvenTree) | [Grocy](https://github.com/grocy/grocy) |
|---|---|---|---|
| Made for | The counter of a small shop | Parts and stock in workshops and companies | Groceries and chores at home |
| State | Live demo | In daily use | In daily use |
| Barcode scanning | Yes | Yes | Yes |
| Expiry dates | Yes | Yes, as an option | Yes |
| Arabic | Yes, right to left | Translated | Its README says right-to-left is not supported yet |
| API and plugins | No | Yes | API |
| Code | On request | Open source (MIT) | Open source (MIT) |

**Choose InvenTree** to track parts, builds and many locations, or if you need an API. **Choose Grocy** for your own kitchen. **Look at EcoStock** to see how a shop can know what it earned and who owes it money.

<sub>Checked in December 2026 against each project's own repository.</sub>

## How it is built

```mermaid
flowchart LR
  UI["Pages<br/>React + TypeScript"] --> Rules["Shop rules<br/>stock, profit, debts"]
  Rules --> Store["Sample shop<br/>kept in your browser"]
  Home["Front page"] --> Shelf["3D shelf<br/>Three.js"]
```

- **Nothing leaves your browser.** The demo has no server, no database, no account and no email. What you change stays on your device.
- **Rules apart from the screens.** Every change to the shop goes through one tested file, so a sale, a return and a payment always agree.
- **Tested like a shopkeeper uses it.** Browser tests sell, return, restock, take payments and scan a barcode filmed by a simulated camera.
- **Light where it matters.** The 3D shelf and the camera reader load only when they are needed, and motion stops for people who ask their device for less.

## Ask for EcoStock

This page shows the project. The code isn't here, and there is nothing to download.

If you want this design or the software, [send a request](https://github.com/Aminehha/ecostock/issues/new?template=request.yml) and say what your shop needs. Requests are public, so please leave out phone numbers and addresses.

---

EcoStock started as a Lovable prototype and keeps its look. The shop rules, debt book, expenses, 3D shelf and tests came after.

Made by [AmineDev](https://github.com/Aminehha). All rights reserved, see [LICENSE](LICENSE).
