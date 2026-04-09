
# e-Shopping E-Commerce Website

This is an e-commerce website where you can shop. e-Shopping is a full-fledged e-commerce website designed to streamline the process of setting up and managing an online store. It provides a user-friendly interface for customers, making it easy to browse products, make purchases, and manage inventory.


## Features

- Responsive and modern user interface.
- Secure user authentication and authorization.
- Shopping cart functionality.
- Order processing and management.
- Payment gateway integration.


## Live Demo

https://e-shopping35.netlify.app/


## Technology

- **Framework:** React 18 (Vite)
- **State Management:** Redux Toolkit & Redux Persist
- **Routing:** React Router DOM v6
- **Styling:** Tailwind CSS
- **Backend/Services:** Firebase (Google Auth), Axios
- **Notifications:** React Toastify

## Project Architecture & Overview

### Technical Architecture
- **State Persistence:** Uses `redux-persist` to sync the shopping cart and user sessions with `localStorage`, ensuring data persists across page reloads.
- **Data Fetching:** Utilizes `axios` to retrieve product information from an external API, integrated with React Router loaders for efficient data pre-fetching.
- **Authentication:** Secure Google Sign-In is managed through Firebase Authentication.

### Directory Structure
- `src/api/`: Centralized data fetching logic.
- `src/redux/`: Global state management, including slices for shopping and user data.
- `src/pages/`: Main application views (Home, Cart, Login).
- `src/components/`: Reusable UI components (Header, Footer, Banner, Product Cards).
- `src/assets/`: Static assets including images and icons.

### Key Functional Workflows
1. **Product Discovery:** Real-time fetching and display of products with detailed view support.
2. **Persistent Cart:** Fully functional cart with add/remove, quantity adjustment, and automatic persistence.
3. **Secure Checkout:** Gated checkout process requiring Google Authentication.

## Screenshots

![App Screenshot](https://i.postimg.cc/0yQTQHXB/eecomerce.png)
![App Screenshot](https://i.postimg.cc/c4DzVB1M/eecomerce-2.png)
![App Screenshot](https://i.postimg.cc/rwBfkhBW/eecomerce-3.png)






