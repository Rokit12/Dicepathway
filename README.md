# Dicepathway

Online shop for laptops, desktops and RAM in Kenya. Customers browse the catalog, then order on WhatsApp (+254 748 033 580), either per product or from the cart.

Everything is in one file, `index.html`: no build step, no dependencies.

## Editing products

Products are in the `P` array near the top of the script in `index.html`. Each line is one product:

```js
{id:"l1", c:"laptop", n:"HP Victus 15 Gaming", s:["Core i5-13420H","16GB"], k:"New", p:124999, o:131000, f:1}
```

- `c`: category (`laptop`, `desktop` or `ram`)
- `n`: name, `s`: spec chips
- `k`: `New` or `Refurbished`
- `p`: price in KSh, `o`: optional old price (shown struck through)
- `f`: order in the "Featured" sort

The WhatsApp number is set in `SHOP_WHATSAPP` in the same script.

## Hosting

Turn on GitHub Pages (Settings → Pages → deploy from the `main` branch, root folder) and the site goes live at `https://rokit12.github.io/dicepathway/`.
