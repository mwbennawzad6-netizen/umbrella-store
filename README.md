# Umbrella Store

Website for Umbrella Store: game statues, figures, trophies, light boxes and collectibles, sorted by game, in Kurdish, Arabic and English. Customers see the products and prices and order on WhatsApp (0751 822 8791).

## Add a product

1. Upload the product's photo into the `photos` folder (Add file → Upload files).
2. Open `index.html`, press the pencil (Edit), and find `const PRODUCTS = [`.
3. Copy the last product, paste it under it, and change the details.
4. Press **Commit changes**. The website updates in about a minute.

Example:

```js
  { name: "Resident Evil Light Box", name_ku: "لایت بۆکسی رێزیدنت ئیڤڵ", name_ar: "صندوق إضاءة ريزدنت إيفل",
    price: 15000, oldPrice: 20000, left: 3, game: "Resident Evil", photo: "resident-evil-light-box.jpg",
    desc: "High-quality Resident Evil light box.", desc_ku: "لایت بۆکسی رێزیدنت ئیڤڵ بە کوالێتی بەرز.", desc_ar: "صندوق إضاءة ريزدنت إيفل بجودة عالية.",
    inStock: true },
```

- `photo`: the photo file name in `photos`. For several photos or an `.mp4` video, write the names one after another with a space; the first photo shows on the card, and the video plays in the product's photo slider.
- `price`: the price now. `oldPrice`: the price before a discount (leave it out if there is no discount; the % off is worked out for you).
- `left`: how many pieces are left (leave it out to hide it). `inStock: false` shows the product as sold out.
- `game`: the game's name, e.g. "Resident Evil" or "Silent Hill". The shop has its own sections for the games listed in `GAME_SECTIONS` (now Call of Duty, Resident Evil, God of War, Red Dead Redemption). Products of any other game go to "Other games" (یارییەکان بە گشتی). To give another game its own section, add its name to `GAME_SECTIONS`.
- `options`: choices with their own price, e.g. `options: [ { name: "Axe only", name_ku: "تەنها تەورەکە", name_ar: "الفأس فقط", price: 25000 }, { name: "With stand", name_ku: "لەگەڵ ستاند", name_ar: "مع الحامل", price: 30000 } ]`. Each choice gets its own WhatsApp order button.
- The last product in the list shows first in the shop. Sold-out products show last.
