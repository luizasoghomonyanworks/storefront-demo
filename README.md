<div align="center">

# Storefront prototype

**A small online store you can click through: catalog, product pages, cart and checkout form, in English and Arabic.**

[**Open the live demo**](https://luizasoghomonyanworks.github.io/storefront-demo/)

<img src="docs/desktop.png" alt="Home page of the demo store with a featured product and the start of the catalog" width="820">

</div>

> [!NOTE]
> This is a prototype. Inkwell Supply is a fictional shop, the products are samples, payments are not connected and no order is really placed. The Arabic copy is a first draft and has not been reviewed by a native speaker.

## What you can try

<table>
<tr>
<td width="33%" valign="top">

**Browse**

Search by name, filter by category, sort by price or name. An empty search result offers one click back to the full catalog.

</td>
<td width="33%" valign="top">

**Buy**

Add from the catalog or from a product page. The cart counts items, shows how much is left until free shipping and remembers its contents after a reload.

</td>
<td width="33%" valign="top">

**Switch language**

One button turns the store into Arabic: right-to-left layout, translated interface and products, prices in SAR instead of USD.

</td>
</tr>
</table>

| Cart | Arabic, right to left |
| --- | --- |
| <img src="docs/cart.png" alt="Cart panel with three products, a free shipping bar and totals" width="400"> | <img src="docs/arabic.png" alt="The same home page in Arabic with a right-to-left layout and prices in SAR" width="400"> |

<div align="center">
<img src="docs/mobile.png" alt="Catalog on a phone screen, two products per row" width="260">
</div>

## What works

- Catalog of nine products with search, category filter and four sort orders
- Product page in a dialog with a description and a quantity picker
- Cart: change quantity, remove, subtotal, shipping (free from $60, otherwise $6) and total
- The cart and the chosen language are saved in the browser
- Checkout form that checks every field and explains what to fix
- English and Arabic, with layout direction and currency switching together
- Phone, tablet and desktop layouts, keyboard navigation, reduced-motion setting respected

## What is not included

A real store needs these, and each is a separate piece of work:

- A payment provider
- An admin area for products, prices, stock and orders
- A server and a database: here the products live inside the page
- Order emails, delivery options, taxes
- Hosting on your own domain

## How it is built

One file, `index.html`: markup, styles and script together, about 46 KB. No framework, no build step and no dependencies apart from two web fonts. That keeps the prototype easy to host anywhere and quick to change.

Checked in Chrome at phone (360 and 390 px), tablet (820 px) and desktop (1320 px) widths: adding and removing products, totals, saving the cart, the checkout form and the language switch.

## Run it locally

Download `index.html` and open it in a browser. Nothing to install.

## Make it your store

Products are a list near the top of the script in `index.html`. Each one has an id, a category, a price, a background colour, a name and a description in both languages, and a small drawing:

```js
{ id: "ruler", cat: "desk", price: 8, tone: "#D9E4FF",
  name: { en: "Steel ruler", ar: "مسطرة فولاذية" },
  kind: { en: "30 cm", ar: "30 سم" },
  text: { en: "Etched markings that will not rub off…", ar: "…" },
  art: svg("…") }
```

Interface texts for both languages sit in one table right below the products, so wording changes do not touch the logic.

---

Personal project, built as a starting point for a store. The shop name and products are invented.
