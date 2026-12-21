<p align="center">
  <img src="images/banner.svg" alt="EcoStock: see what your shop really earns" width="100%">
</p>

<p align="center">
  <b>Stock, customer debts and real profit for small shops.</b><br>
  In English, French and Arabic.
</p>

<p align="center">
  <a href="https://ecostock-delta.vercel.app"><b>Try the live demo</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/Aminehha/ecostock/issues/new?template=request.yml">Get EcoStock for your shop</a>
</p>

<p align="center">
  <img src="images/demo.gif" alt="Selling half a shelf of coffee, recording a sale, taking a debt payment and switching the shop to Arabic" width="100%">
</p>

## The problem

You buy 100 packets of coffee for 25,000 DA and sell 50 of them at 320 DA. Money in minus money out says you **lost 9,000 DA**.

You didn't. You earned 70 DA on each packet sold, so your real profit is **3,500 DA**. The other 12,500 DA is still on the shelf.

EcoStock counts it that way for every product, every delivery and every day.

## What it does

| | |
|---|---|
| **Sell in one line** | Type a name or scan a barcode, press Enter. The profit shows before you confirm. |
| **Return a sale** | Take back all or part of a sale. Stock, profit and debt are corrected together. |
| **Debt book** | Put a sale on a customer's name, take payments, and see each person's history. |
| **Net profit** | Rent, electricity, transport and salaries come off your profit each month. |
| **To-do list** | Empty shelves, goods about to expire and stock that never sells, with how many to buy. |
| **Suppliers** | See who sold you each product, at what price, and who is cheapest. |
| **Barcode scanning** | Use a phone or laptop camera, or a handheld scanner. Pictures never leave the device. |
| **Three languages** | English, French and Arabic. In Arabic the whole layout turns right to left. |

## Screens

<table>
  <tr>
    <td width="50%"><img src="images/today.png" alt="Today page: sell box, latest sales, month total and to-do list"><br><b>Today</b>: sell, and see what you earned</td>
    <td width="50%"><img src="images/products.png" alt="Product list with a shelf bar for each product"><br><b>Products</b>: how full each shelf is</td>
  </tr>
  <tr>
    <td><img src="images/debts.png" alt="Debt book with one customer's history open"><br><b>Debts</b>: who owes what, and why</td>
    <td><img src="images/reports.png" alt="Reports with profit per day and best earners"><br><b>Reports</b>: what earns, and where money goes</td>
  </tr>
  <tr>
    <td><img src="images/arabic.png" alt="The Today page in Arabic, laid out right to left"><br><b>Arabic</b>: fully right to left</td>
    <td align="center"><img src="images/phone.png" alt="The Today page in French on a phone" width="46%"><br><b>Phone</b>: the same shop in your pocket</td>
  </tr>
</table>

## How it compares

InvenTree and Grocy are excellent, much older and much bigger projects. They solve different problems.

| | EcoStock | [InvenTree](https://github.com/inventree/InvenTree) | [Grocy](https://github.com/grocy/grocy) |
|---|---|---|---|
| Made for | The counter of a small shop | Parts and stock in workshops and companies | Groceries and chores at home |
| Barcode scanning | Yes | Yes | Yes |
| Expiry dates | Yes | Yes, as an option | Yes |
| Arabic | Yes, right to left | Translated | Its README says right-to-left is not supported yet |
| API and plugins | No | Yes | API |
| Code | On request | Open source (MIT) | Open source (MIT) |

**Choose InvenTree** to track parts, builds and many locations, or if you need an API. **Choose Grocy** for your own kitchen. **Choose EcoStock** if you sell over a counter and want to know what you earned and who owes you.

<sub>Checked in December 2026 against each project's own repository.</sub>

## How it is built

```mermaid
flowchart LR
  UI["Pages<br/>React + TypeScript"] --> Rules["Shop rules<br/>stock, profit, debts"]
  Rules --> Demo["Demo<br/>your browser only"]
  UI --> Full["Full version<br/>PostgreSQL"]
  Rules -. "same test day,<br/>same results" .- Full
```

- **One set of rules, checked twice.** The demo runs the rules in TypeScript and the full version runs them in PostgreSQL. A test plays the same shop day through both and compares the books.
- **Shops can't see each other.** The database gives each account only its own rows, and tests try to break in from a second account.
- **Tested like a shopkeeper uses it.** Browser tests sell, return, take payments and scan a barcode filmed by a simulated camera.
- **Small on purpose.** No interface kit and no trackers. The camera reader loads only when you scan.

## Get EcoStock

This page shows the project. The code isn't here, and there is nothing to download.

If you want this design, or the full software with its own private database and sign-in, [send a request](https://github.com/Aminehha/ecostock/issues/new?template=request.yml). I'll set up your own version.

Requests are public, so please leave out phone numbers and addresses.

## What's next

- Write off expired or broken goods as a loss
- Print a receipt
- Read a supplier's paper invoice from a photo

---

EcoStock began as a prototype made with Lovable, then was redesigned, rebuilt and extended.

Made by [AmineDev](https://github.com/Aminehha). All rights reserved, see [LICENSE](LICENSE).
