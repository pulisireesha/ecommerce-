# ShopNest – E-Commerce Storefront

A responsive online shopping website built with React and Vite for my college milestone assignment. Products are loaded live from the Fake Store API, and the shopping cart is managed locally and saved in the browser.

## Features

- Product listing loaded from the Fake Store API (nothing is hardcoded)
- Live search by product title
- Category filter using the API categories endpoint
- Sort by price (low to high, high to low)
- Product details page (`/product/:id`)
- Shopping cart page (`/cart`) with increase, decrease and remove buttons
- Item subtotals and grand total that update immediately
- Cart badge in the navbar that shows the total quantity
- Cart saved in localStorage and restored after refresh
- Loading and error messages, empty cart message and a 404 page
- Responsive layout (4 / 3 / 2 / 1 cards per row) with no horizontal scrolling

## Technologies Used

React.js, Vite, JavaScript (ES6+), HTML, CSS (custom, no UI library), React Router DOM, Context API, Fetch API, LocalStorage, Git and GitHub.

## Screenshots

| Home page | Product details |
| --------- | --------------- |
| _Add screenshot here_ | _Add screenshot here_ |

| Cart page | Mobile view |
| --------- | ----------- |
| _Add screenshot here_ | _Add screenshot here_ |

## Folder Structure

```
ecommerce-storefront/
├── public/
│   └── _redirects          (Netlify: makes page refresh work)
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── ProductCard.jsx
│   │   └── Footer.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── ProductDetails.jsx
│   │   ├── Cart.jsx
│   │   └── NotFound.jsx
│   ├── context/
│   │   └── CartContext.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── .gitignore
├── index.html
├── package.json
├── vercel.json             (Vercel: makes page refresh work)
├── vite.config.js
└── README.md
```

## Installation

Make sure Node.js (version 18 or newer) is installed.

```bash
git clone https://github.com/YOUR-USERNAME/ecommerce-storefront.git
cd ecommerce-storefront
npm install
```

## How to Run

```bash
npm run dev       # start the development server (http://localhost:5173)
npm run build     # create the production build in the dist folder
npm run preview   # preview the production build locally
```

## API Information

Base URL: `https://fakestoreapi.com`

| Endpoint | Used for |
| -------- | -------- |
| `GET /products` | All products on the home page |
| `GET /products/:id` | Product details page |
| `GET /products/categories` | Category dropdown |
| `GET /products/category/:categoryName` | Filtering by category |

The API's cart endpoint is not used. The cart is handled with React state, Context API and localStorage.

## Links

- GitHub repository: `https://github.com/YOUR-USERNAME/ecommerce-storefront`
- Live deployment: `https://YOUR-SITE-NAME.netlify.app`

## Deployment

### Netlify

1. Push the project to GitHub.
2. Log in to Netlify and choose **Add new site → Import an existing project**.
3. Connect GitHub and select the repository.
4. Use these settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Click **Deploy site**. The `public/_redirects` file makes sure refreshing `/cart` or `/product/1` does not show a 404.

### Vercel

1. Push the project to GitHub.
2. Log in to Vercel and choose **Add New → Project**, then import the repository.
3. Vercel detects Vite automatically. Check these settings:
   - Framework preset: Vite
   - Build command: `npm run build`
   - Output directory: `dist`
4. Click **Deploy**. The `vercel.json` file handles page refresh on React Router routes.

## Git Commit Plan

Run these as you finish each step (replace file names if yours differ):

```bash
git init
git add .gitignore package.json vite.config.js index.html src/main.jsx
git commit -m "Initial React project setup"

git add src/components/Navbar.jsx src/App.jsx
git commit -m "Create navbar component"

git add src/pages/Home.jsx
git commit -m "Integrate Fake Store API"

git add src/components/ProductCard.jsx
git commit -m "Display product cards"

git commit -am "Add search functionality"
git commit -am "Add category filtering"
git commit -am "Implement product sorting"

git add src/pages/ProductDetails.jsx
git commit -m "Create product details page"

git add src/context/CartContext.jsx
git commit -m "Implement cart context"

git add src/pages/Cart.jsx
git commit -m "Add quantity controls"

git commit -am "Add localStorage persistence"

git add src/pages/NotFound.jsx src/components/Footer.jsx
git commit -m "Add 404 page and footer"

git add src/index.css
git commit -m "Improve responsive styling"

git add README.md public vercel.json
git commit -m "Add README documentation"

git commit -am "Final project cleanup"

git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ecommerce-storefront.git
git push -u origin main
```

Tip: commit in small steps while you build, so the history shows real progress.

## AI Usage Note

I used AI assistance (Claude) for learning, coding guidance and debugging while building this project. I reviewed the code, tested every feature myself and can explain how each part works.
