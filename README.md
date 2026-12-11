# ShopEase
A React storefront (college milestone project) using https://fakestoreapi.com.

Features: product listing, search, category filter, price sort, details page, cart with quantity and totals, LocalStorage, loading and error messages, 404 page, responsive layout.

Tech: React, Vite, JavaScript, React Router DOM, Context API, Fetch API, plain CSS.

## Run
Install Node.js (LTS), open this folder in VS Code, then:

    npm install
    npm run dev

Open http://localhost:5173. Production check: `npm run build`

## Files (for viva)
    index.html               the single HTML page; React draws inside #root
    package.json             libraries and commands
    vite.config.js           turns on React support in Vite
    vercel.json              stops 404 errors when refreshing a page on Vercel
    .gitignore               files Git must not upload
    src/main.jsx             starts React, adds the router and cart provider
    src/App.jsx              the routes (which URL shows which page)
    src/index.css            all styling and media queries
    src/context/CartContext.jsx   cart data and functions, shared with all pages
    src/components/Navbar.jsx     logo, links, search box, cart count
    src/components/Footer.jsx     bottom text
    src/components/ProductCard.jsx  one product (receives it as a prop)
    src/components/Loader.jsx       loading text
    src/components/ErrorMessage.jsx error text and retry button
    src/pages/Home.jsx            fetch, categories, featured, search, filter, sort
    src/pages/ProductDetails.jsx  one product, chosen by the id in the URL
    src/pages/Cart.jsx            quantities, remove, totals
    src/pages/NotFound.jsx        404 page

## Viva points
- useState stores changing values. useEffect runs code after rendering (fetching, saving).
- Context avoids passing the cart through many levels of props.
- key lets React tell list items apart.
- LocalStorage holds text only, so we use JSON.stringify and JSON.parse.
- Search text lives in the URL, so the Navbar and Home share it.
- Featured products are the 4 highest rated.

## Test checklist
- [ ] Products load; turn off internet and refresh the data to see the error
- [ ] Search, each category and both sort orders work
- [ ] View Details works; /abc shows the 404 page
- [ ] Add, +, -, Remove and totals are correct
- [ ] Cart stays after refresh
- [ ] Mobile view has no sideways scroll; console has no errors

## GitHub upload
Create an empty repository named shopease on GitHub. Commit in steps as you read and test each part:

    git init
    git add package.json vite.config.js index.html .gitignore
    git commit -m "Set up Vite React project"
    git add src/index.css
    git commit -m "Add ShopEase styles and responsive layout"
    git add src/context
    git commit -m "Add cart context with LocalStorage"
    git add src/components/Navbar.jsx
    git commit -m "Add navbar with search and cart count"
    git add src/components/Footer.jsx
    git commit -m "Add footer"
    git add src/components/Loader.jsx src/components/ErrorMessage.jsx
    git commit -m "Add loading and error components"
    git add src/components/ProductCard.jsx
    git commit -m "Add product card"
    git add src/pages/Home.jsx
    git commit -m "Add home page with search, filter and sort"
    git add src/pages/ProductDetails.jsx
    git commit -m "Add product details page"
    git add src/pages/Cart.jsx
    git commit -m "Add cart page with totals"
    git add src/pages/NotFound.jsx
    git commit -m "Add 404 page"
    git add src/App.jsx src/main.jsx
    git commit -m "Connect routes and cart provider"
    git add README.md vercel.json
    git commit -m "Add README and Vercel config"
    git branch -M main
    git remote add origin https://github.com/YOUR-USERNAME/shopease.git
    git push -u origin main

## Deploy on Vercel
1. Sign in at vercel.com with GitHub.
2. Add New > Project, import shopease.
3. Framework: Vite, build command `npm run build`, output `dist`.
4. Click Deploy, then add the link here: LIVE LINK

## Screenshots
Create a `screenshots` folder. Desktop: capture Home, Details and Cart (Windows: Win+Shift+S).
Mobile: press F12, then Ctrl+Shift+M, choose a phone, and use "Capture screenshot" in the device toolbar menu.
Add them here as `![Home](screenshots/home.png)`, then commit and push.

## AI assistance note
The initial source code, styling and README were generated with Claude (an AI assistant) from my requirements.
(Add what you tested or changed yourself.)
