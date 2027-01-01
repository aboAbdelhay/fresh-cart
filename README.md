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

## What is inside

| File | What it does |
|---|---|
| `src/App.jsx` | Routes, including the protected ones |
| `src/Components/Products, src/Components/ProductDetails` | Product list and product page |
| `src/Components/Cart, src/Components/Checkout, src/Components/Allorders` | Cart, payment and order history |
| `src/Components/WishList` | Saved products |
| `src/Components/Login, src/Components/Register, src/Components/ForgetPassword` | Accounts and password reset |
| `src/Hooks` | Data hooks for products, brands, categories, cart and wishlist |
