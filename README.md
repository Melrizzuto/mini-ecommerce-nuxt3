# 🛍️ Mini e-commerce · Nuxt 3

A small fashion store built with **Nuxt 3**, **Vue 3** and **Pinia**, with a real server layer:
products come through a validated API proxy, and users register and log in with hashed passwords.

**Live demo → [mini-shop-black.vercel.app](https://mini-shop-black.vercel.app/)**

<p>
  <img src="https://img.shields.io/badge/Nuxt_3-00DC82?logo=nuxt.js&logoColor=white" alt="Nuxt 3" />
  <img src="https://img.shields.io/badge/Vue_3-4FC08D?logo=vue.js&logoColor=white" alt="Vue 3" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Pinia-FFD859?logo=vue.js&logoColor=black" alt="Pinia" />
  <img src="https://img.shields.io/badge/Tailwind_4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white" alt="Zod" />
  <img src="https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white" alt="Vercel" />
</p>

---

## What you can do

- **Browse and filter** the catalogue by category, with the filter kept in the URL (`/products?cat=mens-clothing`), so every view can be shared.
- **Open a product page** with details and optimized images (`@nuxt/image`, WebP/AVIF, 1x/2x).
- **Fill a cart** that survives a reload: quantities, remove, clear, live subtotal and total.
- **Apply a coupon.** Try `NEWYOU20` for 20% off.
- **Save a wishlist**, also kept across sessions.
- **Sign up, log in, log out.** Passwords are hashed with bcrypt; the session lives in an `HttpOnly` cookie, and checkout asks you to log in first.
- **Switch to dark mode**, remembered per device.

## How it's built

```
pages/            index · products · products/[id] · cart · wishlist · checkout · login · register · about
components/       Header · Footer · ProductCard · ThemeToggle
stores/           cart.ts (items, coupon, getters for count/subtotal/discount/total) · wishlist.ts
plugins/          cartPersist.client.ts: rehydrates the cart and saves it on every change
composables/      useAuth.ts
middleware/       auth.global.ts: sends you to /login before checkout
server/api/
  products/       index.ts (list + category filter) · [id].ts (single product)
  auth/           register · login · session · logout
server/types/     Product · Cart · User
```

### The interesting parts

**A server proxy instead of calling the API from the browser.** The pages never talk to the
[Fake Store API](https://fakestoreapi.com/) directly. `server/api/products` fetches it, validates the
query with **Zod**, normalizes categories into slugs (`"men's clothing"` → `mens-clothing`) and returns
clean errors: `400` for a bad query, `502` when the upstream API is down. The frontend gets one
stable contract even if the source changes.

**Auth on Nitro, without a third-party service.** `register` hashes the password with **bcryptjs**
and stores users through Nitro's `useStorage`; `login` compares the hash and sets an `HttpOnly`,
`SameSite=Lax`, `Secure`-in-production cookie; `session` tells the UI who is logged in.

**State that belongs to the user stays with the user.** Cart and wishlist are Pinia stores with typed
getters (`count`, `subtotal`, `discountAmount`, `total`), persisted to `localStorage` with versioned
keys (`cart:v1`, `wishlist:v1`) so the shape can change later without breaking old data.

## Run it locally

```bash
git clone https://github.com/Melrizzuto/mini-ecommerce-nuxt3.git
cd mini-ecommerce-nuxt3
npm install
npm run dev      # http://localhost:3000
```

## What I'd do next

- Move users from Nitro storage to a real database and sign the session cookie.
- A real order summary step on checkout.
- Unit tests for the cart store and the API routes.

---

Made by **[Melania Rizzuto](https://github.com/Melrizzuto)** · [c.lab studio](https://clabstudiomilano.com), Milan.
Product data from the public [Fake Store API](https://fakestoreapi.com/). Learning project, not a real shop.
