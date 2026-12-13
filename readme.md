# FoodFlow — Food Ordering Web Application

A full-stack food ordering web application developed as part of Web Engineering Assignment 1 at Karachi Institute of Economics & Technology (KIET).

## Tech Stack

- **Frontend:** React.js
- **State Management:** React Context API
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **API Communication:** REST API

## Project Scope

Assignment 1 focuses on the complete User Portal. Customers can browse restaurant dishes, filter categories, add dishes to their cart, review their order and place orders.

The menu and orders are stored permanently in MongoDB.

---

# User Flows

## 1. Application Initialization

- UF-01: User opens the application.
- UF-02: Homepage displays restaurant branding.
- UF-03: Application fetches menu from the backend.
- UF-04: Display loading spinner while fetching menu.
- UF-05: Display menu when API request succeeds.
- UF-06: Display friendly error when API request fails.
- UF-07: Display retry option after an API failure.
- UF-08: Display an empty-menu message if no dishes exist.
- UF-09: Refresh application and fetch menu again.
- UF-10: Handle network disconnection gracefully.

## 2. Menu Browsing

- UF-11: View all available dishes.
- UF-12: View dish image, name, description and price.
- UF-13: View dish category.
- UF-14: Browse menu cards dynamically using fetched data.
- UF-15: View newly added database dishes after refreshing.
- UF-16: View a dish through its individual API endpoint.
- UF-17: Handle unknown dish IDs with a 404 response.

## 3. Category Filtering

- UF-18: View all dishes using All category.
- UF-19: Filter dishes by Burgers.
- UF-20: Filter dishes by Pizza.
- UF-21: Filter dishes by Drinks.
- UF-22: Filter dishes by Desserts.
- UF-23: Switch between different categories.
- UF-24: Display an empty state if a category has no dishes.

## 4. Dish Interactions

- UF-25: Add a dish to the cart.
- UF-26: Prevent adding the same dish multiple times.
- UF-27: Add multiple different dishes.
- UF-28: Display Added state after adding a dish.
- UF-29: Disable Add to Order button when a dish is already added.
- UF-30: Disable Add to Order button for sold-out dishes.
- UF-31: Update navbar cart badge after adding a dish.
- UF-32: Display the correct cart item count.

## 5. Shopping Cart — Context API

- UF-33: Open My Order panel.
- UF-34: Display an empty cart message.
- UF-35: Display all selected dishes.
- UF-36: Display dish names and prices.
- UF-37: Calculate total using Array.reduce().
- UF-38: Update total whenever a dish is added.
- UF-39: Remove a dish from the cart.
- UF-40: Recalculate total after removing a dish.
- UF-41: Update navbar badge after removal.
- UF-42: Display empty cart state after removing all dishes.
- UF-43: Close and reopen the cart panel.

## 6. Customer Information

- UF-44: Enter customer name before placing an order.
- UF-45: Validate empty customer name.
- UF-46: Reject whitespace-only names.
- UF-47: Validate maximum name length.
- UF-48: Accept valid customer information.
- UF-49: Handle special characters safely.

## 7. Place Order

- UF-50: Place an order containing selected dishes.
- UF-51: Validate cart before submission.
- UF-52: Validate customer name before submission.
- UF-53: Send order information to Express backend.
- UF-54: Validate order data on the backend.
- UF-55: Verify dish IDs against MongoDB.
- UF-56: Calculate the order total using database prices.
- UF-57: Save order information in MongoDB.
- UF-58: Save individual ordered dishes.
- UF-59: Generate a unique order ID.
- UF-60: Return successful order response.
- UF-61: Display Order #N placed! confirmation.
- UF-62: Clear cart after successful order.
- UF-63: Prevent duplicate order submissions.
- UF-64: Preserve cart if order submission fails.
- UF-65: Handle database and server errors.
- UF-66: Handle invalid or deleted dish IDs.
- UF-67: Support placing another order after success.

## 8. Navbar and Navigation

- UF-68: Navigate to homepage using restaurant logo.
- UF-69: Navigate to Menu section.
- UF-70: Open My Order panel from navbar.
- UF-71: Display live cart badge.
- UF-72: Navigate between page sections.
- UF-73: Support responsive navigation on mobile devices.

## 9. Error Handling and Edge Cases

- UF-74: Handle unavailable backend server.
- UF-75: Handle MongoDB connection failures.
- UF-76: Handle invalid API responses.
- UF-77: Handle missing dish images using fallback images.
- UF-78: Handle long dish names and descriptions.
- UF-79: Reflect updated dish prices after menu refresh.
- UF-80: Reflect sold-out dish availability.
- UF-81: Reject orders containing unavailable dishes.
- UF-82: Handle database failures during order creation.
- UF-83: Maintain database consistency when saving orders.
- UF-84: Recover gracefully after restarting the backend.

---

# API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/menu` | Get all dishes |
| GET | `/api/menu/:id` | Get a specific dish |
| POST | `/api/orders` | Place a new order |

# MongoDB Collections

### 1. dishes

Stores restaurant menu information.

Suggested fields:

- name
- description
- price
- category
- image
- isAvailable

### 2. orders

Stores customer order information.

Suggested fields:

- customerName
- items
- totalAmount
- createdAt

### 3. order items

Individual ordered dishes can be stored as embedded items inside the order document, including dish ID, name, price and quantity at the time of purchase.

---

# Important Requirements

- Menu must be fetched dynamically from MongoDB.
- No hardcoded menu data in React.
- Use React Context API for global cart management.
- Use reusable React components.
- Use `.map()` with unique keys for menu rendering.
- Use `.reduce()` for cart total calculations.
- Backend must validate all incoming order requests.
- Never trust prices or totals submitted by the frontend.
- Save orders permanently in MongoDB.
- Show proper loading, success, empty and error states.
- Keep frontend and backend properly separated.

# Future Scope — Assignment 2

The project will be extended with an Admin Portal featuring:

- Admin authentication.
- Admin dashboard.
- View all dishes.
- Add new dishes.
- Edit existing dishes.
- Delete dishes.
- Manage dish availability.
- View all customer orders.
- View individual order details.

**Note:** Assignment 1 focuses exclusively on the User Portal. Admin functionality belongs to Assignment 2.

---

**Project:** FoodFlow  
**Course:** Web Engineering  
**Institute:** Karachi Institute of Economics & Technology (KIET)  
**Instructor:** Ms. Bushra Waheed  
**Assignment:** 01 — Food Ordering Web Application  
**Database:** MongoDB