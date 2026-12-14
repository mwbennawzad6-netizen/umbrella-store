# Umbrella Store

Website for Umbrella Store: game statues, figures, trophies and collectibles. Customers see the products and prices and order on WhatsApp (0751 822 8791).

## Add a product

1. Upload the product's photo into the `photos` folder (Add file → Upload files).
2. Open `index.html`, press the pencil (Edit), and find `const PRODUCTS = [`.
3. Copy the last product line, paste it under it, and change the name, price, category and photo file name.
4. Press **Commit changes**. The website updates in about a minute.

Example line:

```js
{ name: "Leon statue 30 cm", price: 75000, category: "Statues", photo: "leon.jpg", desc: "Resin, 30 cm", inStock: true },
```

Set `inStock: false` to show a product as sold out. The last line in the list shows first in the shop.
