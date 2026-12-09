# Dicepathway

Online shop for laptops, desktops and RAM in Kenya. Customers browse the catalog, then order on WhatsApp (+254 748 033 580), either per product or from the cart.

Everything is in one file, `index.html`: no build step, no dependencies.

## Editing products

Products live in `products.json` (one object per product) and photos in `img/<id>.webp`:

```json
{"id":"66ea6728-b34","c":"laptop","n":"Dell Pro 14 Plus ...","s":["Core Ultra 7 255U","16GB DDR5"],"k":"New","p":214999,"o":219999,"b":"Dell","f":0,"i":1}
```

- `c`: category (`laptop`, `desktop`, `aio` or `ram`)
- `n`: name, `s`: spec chips, `b`: brand
- `k`: `New`, `Ex-UK`, `Refurbished` or empty
- `p`: price in KSh, `o`: optional old price (shown struck through)
- `f`: order in the "Featured" sort
- `i`: 1 if `img/<id>.webp` exists (otherwise a drawing is shown)
- `st`: optional stock note such as `Limited stock`

The WhatsApp number is set in `SHOP_WHATSAPP` in the script in `index.html`. Hero photos are in `hero/`.

## Hosting

Turn on GitHub Pages (Settings → Pages → deploy from the `main` branch, root folder) and the site goes live at `https://rokit12.github.io/dicepathway/`.
