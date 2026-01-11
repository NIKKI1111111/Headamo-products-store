🛍️ Products Store – React Application

  A simple and clean React application that displays a list of electronic products with search, filter, sort, and detail view functionality. Built using React Class Components only.

✨ Features
    📦 Product Listing

    -Displays electronic products as cards

    Each product shows:

        Image

        Name

        Category

        Status badge

        Created date

    🔍 Search

        Search products by name

        Case-insensitive

        Updates results instantly

    🧰 Filters

        Filter by Category

        Filter by Status

        Multiple filters can be applied together

    ↕️ Sorting

        Sort products by:

        Name (A → Z)

        Date (Newest first)

        Sorting works together with search and filters

    📄 Product Detail View

        Clicking a product opens a detailed view

    🎨 UI & UX

        Refined card design

        Subtle hover effects

        Smooth transitions (150–250ms)

        Loading and empty states

        Keyboard-friendly inputs and dropdowns

🛠️ Tech Stack

    React

    JavaScript (ES6)

    CSS

    Class Components only (no hooks)

📂 Project Structure
    src/
    │── components/
    │   ├── ProductList/
    │   ├── ProductItem/
    │   └── ProductDetail/
    │
    │── data.js
    │── App.js
    │── App.css
    │── index.js

▶️ How to Run the Project

Install dependencies

  npm install


Start the development server

  npm start


Open in browser:

  http://localhost:3000

🧠 Application Flow

  App loads product list

  User can:

     Search products

     Filter by category or status

     Sort by name or date

     Clicking a product opens Product Detail View

     User can return back to product list



📌 Notes

   No external UI libraries used

   No React hooks used

   State management handled using component state




👨‍💻 Author

  Nikhil Kumar Battula
  MERN Stack Developer (Trainee)