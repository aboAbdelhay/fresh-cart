# Fresh Cart

The front end of an online store, built as the graduation project for the Front-End track at Route Academy.

**Live site:** https://fresh-cart-alpha.vercel.app/

![Fresh Cart product list](https://aboabdelhay.github.io/portfolio/img/fresh-cart.jpg)

## Features

- Registration, sign-in and password reset by code
- Products, categories, brands and product details
- Wishlist and cart
- Saved addresses, cash orders and online checkout with Stripe
- Order history
- Protected routes for signed-in users

## Built with

| Need | Used |
|---|---|
| Interface | React, React Router, Tailwind CSS, Flowbite |
| Server data | React Query, Axios |
| Shared state | Context API |
| Forms | Formik, Yup |
| Build | Vite |

The store API is provided by Route Academy (`ecommerce.routemisr.com`).

## Run it

```bash
npm install
npm run dev
```

## Structure

- `src/Components`: pages and shared components
- `src/Hooks`: data hooks for products, brands, categories, cart and wishlist
