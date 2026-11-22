# PreSareeFinder

A web-based saree discovery and shopping application developed as part of the Frontend Web Development course at KLH University.

PreSareeFinder brings saree listings from multiple stores into one interface. Customers can explore products, manage wishlists and carts, while store administrators can manage their product listings.

## Features

### Customer Interface
- Browse sarees from six stores.
- Search and filter products by category and price.
- Preview saree details.
- Add and remove sarees from a wishlist.
- Add and remove items from the shopping cart.
- View cart items and order summaries.
- Use the demo checkout flow.

### Store Admin Interface
- Separate demo admin access for each store.
- Add, edit and delete saree listings.
- Update product images, prices, discounts and stock availability.
- Save catalogue changes in browser storage.

## Technologies Used

| Technology | Application |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling and layouts |
| JavaScript | Application logic and interactions |
| DOM | Dynamic page updates |
| localStorage | Catalogue, wishlist and cart data |
| sessionStorage | Login session data |
| FileReader API | Browser-based image handling |

## How It Works

- The application loads the saree catalogue from browser localStorage.
- Customer wishlist and cart data are saved in localStorage.
- Login session details are maintained using sessionStorage.
- Store administrators can update product information through the admin interface.

## Running the Project

1. Open the `PreSareeFinder-Project(FWD)` folder.
2. Navigate to `PreSareeFinder-FWD/saree-finder-v2`.
3. Open `login.html` in a browser or use VS Code Live Server.
4. Use the demo accounts displayed on the login page.

## Implementation Scope

This is a frontend demonstration using browser-side storage. It does not currently include a backend database, server-side authentication or a real payment gateway. The checkout flow demonstrates frontend navigation and cart-clearing behaviour.

## Project Documents

- [Frontend Web Development Poster](./FWD_POSTER.pdf)
- [Project Report](./PreSareeFinder.pdf)
- [Application Documentation](./PreSareeFinder-Project(FWD)/PreSareeFinder-FWD/saree-finder-v2/README.md)

---

**Course:** Frontend Web Development
**Programme:** B.Tech - Computer Science and Information Technology
**Institution:** KLH University
