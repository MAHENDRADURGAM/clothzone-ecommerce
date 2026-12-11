# ClothZone — Clothing Store

<p align="center">
  <a href="https://mahendradurgam.infinityfreeapp.com/">
    <img src="https://mahendradurgam.infinityfreeapp.com/assets/images/s1.png" alt="ClothZone collection banner from the live store" width="100%">
  </a>
</p>

ClothZone is a full-stack clothing store built with PHP and MySQL. Browse products for men, women, and kids, manage a cart and wishlist, and place orders with Razorpay or cash on delivery.

<p align="center">
  <a href="https://mahendradurgam.infinityfreeapp.com/"><strong>Open the live store →</strong></a>
</p>

### Product photos from the live store

<table>
  <tr>
    <td align="center"><img src="https://mahendradurgam.infinityfreeapp.com/assets/products/kidhoddie.jpg" alt="Kids hoodie" width="150"><br>Kids hoodie</td>
    <td align="center"><img src="https://mahendradurgam.infinityfreeapp.com/assets/products/balmain.jpg" alt="Hoodie" width="150"><br>Hoodie</td>
    <td align="center"><img src="https://mahendradurgam.infinityfreeapp.com/assets/products/downshoulder_tshirt.png" alt="Oversized T-shirt" width="150"><br>Oversized T-shirt</td>
  </tr>
  <tr>
    <td align="center"><img src="https://mahendradurgam.infinityfreeapp.com/assets/products/jeans.jpg" alt="Black jeans" width="150"><br>Black jeans</td>
    <td align="center"><img src="https://mahendradurgam.infinityfreeapp.com/assets/products/hoddie.jpg" alt="Hoodie" width="150"><br>Hoodie</td>
    <td align="center"><img src="https://mahendradurgam.infinityfreeapp.com/assets/products/shorts.webp" alt="Shorts" width="150"><br>Shorts</td>
  </tr>
</table>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-Storefront-777BB4?logo=php&logoColor=white" alt="Built with PHP">
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white" alt="Uses MySQL">
  <img src="https://img.shields.io/badge/Payments-Razorpay-2B84EA" alt="Razorpay payments">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT license">
</p>

## What you can do

- Browse clothing collections for men, women, and kids, and search the catalog.
- Create an account, manage a profile, and view orders.
- Add products to a shopping cart or wishlist.
- Check out with Razorpay or choose cash on delivery.
- Use the admin area to manage products, orders, and users.

## Built with

| Area | Tools |
| --- | --- |
| Server | PHP |
| Database | MySQL |
| Storefront | HTML, CSS, JavaScript, Bootstrap |
| Payments | Razorpay |
| Hosting | InfinityFree |

## Run it locally

You'll need PHP, MySQL, and a local web server such as XAMPP or WAMP.

1. Clone the project into your web server's document root:

   ```bash
   git clone https://github.com/MAHENDRADURGAM/clothzone-ecommerce.git
   ```

2. Create a MySQL database named `clothzone` and import [`install.sql`](install.sql).
3. Copy [`config.example.php`](config.example.php) to `config.php` and add your local settings. Configure the database connection in `db.php`, and keep real credentials out of commits.
4. Add Razorpay test keys if you want to try the payment flow. Keep private keys out of the repository.
5. Start Apache and MySQL, then open the project in your browser, for example `http://localhost/clothzone-ecommerce/`.

See [`README_DEPLOY.md`](README_DEPLOY.md) for the deployment notes.

## Project structure

```text
.
├── account/       # Sign in, registration, and customer session pages
├── actions/       # Cart and wishlist actions
├── admin/         # Admin pages and product/order management
├── archive/       # Older backup files kept for reference
├── includes/      # Shared navigation, footer, and access checks
├── integrations/  # External product search and API helpers
├── payments/      # Payment and order submission endpoints
├── store/         # Catalog, cart, checkout, profile, and order pages
├── index.php      # Store homepage
├── 404.php        # Not found page
├── config.example.php
├── config.php     # Local application settings
├── db.php         # Database connection
└── install.sql    # Database schema and starter data
```

Apache rewrite rules in [`.htaccess`](.htaccess) keep the existing public page URLs working while the PHP files are grouped into folders.

## Live demo

[Visit ClothZone](https://mahendradurgam.infinityfreeapp.com/)

The live site uses its own database and payment configuration. Please don't enter real payment details while exploring the demo.

## License

Released under the [MIT License](LICENSE).

## Author

[Mahendra Durgam](https://github.com/MAHENDRADURGAM)

