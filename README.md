## Inventory Management System

A full-stack Inventory Management System built using FastAPI, React.js, and MySQL to manage product inventory through a RESTful API. The application provides essential CRUD (Create, Read, Update, Delete) operations, allowing users to efficiently add, retrieve, update, search, and delete product records.

The project demonstrates full-stack development, REST API integration, database management, and backend development using modern technologies.

## 🚀 Features

View All Products – Retrieve and display all available products.

Search Products – Fetch individual product details using their unique ID.

Add Products – Add new products to the inventory.

Update Products – Modify existing product information.

Delete Products – Remove products from the inventory.

Database Integration – Store and manage product information using MySQL.

RESTful API – Handle frontend and backend communication through FastAPI endpoints.

Responsive Frontend – Interact with inventory data through a React-based user interface.

## 📁 Project Structure

```text
inventory-management/
│
├── backend/
│   ├── main.py              # FastAPI application and API endpoints
│   ├── config.py            # Application configuration
│   ├── database.py          # SQLAlchemy Base and Product database model
│   ├── models.py            # Pydantic schemas for data validation
│   ├── requirements.txt     # Backend dependencies
│   └── .env.example         # Environment variable template
│
├── frontend/
│   ├── public/              # Static assets
│   ├── src/                 # React components and application logic
│   ├── package.json         # Frontend dependencies and scripts
│   └── package-lock.json    # Dependency lock file
│
├── .gitignore               # Files excluded from Git
└── README.md                # Project documentation
```
