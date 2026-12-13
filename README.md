# CST3144 After-School Lessons: Vue Front End

The Vue 3 front end for the after-school lesson booking coursework. It loads lesson data from the project's Express API, lets visitors search, filter, and sort lessons, and presents the cart and order confirmation views.

## Live application and project links

- Live site: [GitHub Pages](https://amanitenno-ui.github.io/CST3144_M00925710_Frontend/)
- Front-end repository: [GitHub](https://github.com/amanitenno-ui/CST3144_M00925710_Frontend)
- Backend repository: [GitHub](https://github.com/amanitenno-ui/CST3144_M00925710)
- Lessons API: [Render](https://cst3144-m00925710.onrender.com/lessons)
- [Backend route and code guide](https://github.com/amanitenno-ui/CST3144_M00925710/blob/main/ROUTE-AND-CODE-GUIDE.md)

## Run locally

1. Follow the backend repository's instructions to configure MongoDB Atlas and start the Express API on port `3000`.
2. Open this repository's `index.html` with a local web server such as VS Code Live Server.

The app uses `http://localhost:3000` on `localhost` or `127.0.0.1`; on GitHub Pages it uses the Render API. Vue 3 is loaded from the unpkg CDN, so the browser needs internet access.

## Main files

- `index.html` contains the Vue views, reactive state, API calls, lesson loop, cart, and checkout flow. Styling is included in the page.
- `catalog.mjs` contains reusable functions for linking teachers to lessons, filtering, and sorting.
- `test/catalog.test.mjs` covers teacher matching, combined filters, and ascending/descending sorting.

The order endpoint saves the order; after a successful response, the front end sends `PUT /lessons/:id` requests to persist updated availability. These are separate requests, so the page displays a warning if the order is accepted but an availability update fails.
