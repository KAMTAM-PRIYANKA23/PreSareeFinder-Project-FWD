# PreSareeFinder - Frontend Web Application

A multi-page saree discovery and shopping application developed as part of the Frontend Web Development course at KLH University.

The application brings saree listings from multiple stores into one interface, with separate customer and store-admin experiences.

## Project Structure

```text
saree-finder-v2/
â”‚
â”œâ”€â”€ login.html
â”œâ”€â”€ signup.html
â”‚
â”œâ”€â”€ pages/
â”‚   â”œâ”€â”€ user-dashboard.html
â”‚   â”œâ”€â”€ sarees.html
â”‚   â”œâ”€â”€ wishlist.html
â”‚   â”œâ”€â”€ cart.html
â”‚   â”œâ”€â”€ checkout.html
â”‚   â””â”€â”€ admin-dashboard.html
â”‚
â”œâ”€â”€ css/
â”‚   â””â”€â”€ styles.css
â”‚
â””â”€â”€ js/
    â”œâ”€â”€ data.js
    â”œâ”€â”€ auth.js
    â”œâ”€â”€ user.js
    â””â”€â”€ admin.js
```

## Features

### Customer Interface

- Browse a catalogue of 24 default sarees across six stores.
- Search sarees and filter them by name, price and category.
- View product details through a preview modal.
- Add and remove sarees from a wishlist.
- Manage cart items and view the order summary.
- Continue through the demo checkout flow.

### Store Admin Interface

- Separate demo admin accounts for six stores.
- View and manage saree listings for the assigned store.
- Add new sarees with product details and images.
- Edit existing product information.
- Update product images, prices, discounts and stock availability.
- Delete saree listings with a confirmation step.

## Stores Included

- Kalaniketan
- Chennai Shopping Mall
- South India Shopping Mall
- She Needs
- Manyavar
- Mangalya

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and forms |
| CSS3 | Styling and page layouts |
| JavaScript | Application functionality |
| DOM Manipulation | Dynamic page updates |
| localStorage | Saving catalogue data in the browser |
| sessionStorage | Maintaining login session details |
| FileReader API | Reading selected image files in the browser |

## Application Flow

1. Customers and administrators access the application through the login page.
2. Login details are checked against the demo account data in `data.js`.
3. After login, users are directed to the appropriate customer or admin pages.
4. Customers browse sarees and manage their wishlist and cart.
5. Store administrators manage the product listings assigned to their store.

## Running the Project

1. Open the project folder in Visual Studio Code.
2. Open the `saree-finder-v2` folder.
3. Open `login.html` using a browser or VS Code Live Server.
4. Use the demo account details available in the application's login page and `js/data.js`.

## Code Organisation

| File | Responsibility |
|---|---|
| `data.js` | Default saree catalogue, demo accounts, browser storage and helper functions |
| `auth.js` | Login, registration, session handling and page access checks |
| `user.js` | Customer-side product display, wishlist, cart and related interactions |
| `admin.js` | Admin-side product management |

## Implementation Scope

This project is a frontend application that uses browser storage for its demo data and login sessions.

- Authentication and page access checks are handled through client-side JavaScript.
- Catalogue changes are stored in browser localStorage.
- The checkout flow demonstrates the frontend process; it does not connect to a real payment gateway or backend order-processing system.
- It does not currently use a server-side database or server-side authentication.

---

**Course:** Frontend Web Development
**Programme:** B.Tech - Computer Science and Information Technology
**Institution:** KLH University
