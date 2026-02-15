# Shop App Laravel Vue

[![Build](https://img.shields.io/github/actions/workflow/status/dawidolko/Shop-App-Laravel-Vue/Build.yml?label=build&logo=github)](https://github.com/dawidolko/Shop-App-Laravel-Vue/actions)
[![License](https://img.shields.io/github/license/dawidolko/Shop-App-Laravel-Vue)](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/dawidolko/Shop-App-Laravel-Vue?style=social)](https://github.com/dawidolko/Shop-App-Laravel-Vue/stargazers)

## Overview

A modern full-stack e-commerce application combining Laravel backend with Vue.js frontend. This project delivers a complete online shopping experience with product management, shopping cart, order processing, and real-time updates, showcasing the power of Laravel and Vue.js integration.

### Key Features

- 🛍️ **Product Catalog** - Browse and search products
- 🛒 **Shopping Cart** - Real-time cart updates with Vue.js
- 💳 **Order Management** - Complete checkout and payment flow
- 👤 **User Authentication** - Secure login and registration
- 📊 **Admin Dashboard** - Manage products, orders, and customers
- 🔍 **Advanced Search** - Filter and sort products
- 📱 **Responsive Design** - Optimized for all devices
- ⚡ **SPA Experience** - Fast, seamless navigation

## Technology Stack

- **Laravel** - Backend PHP framework
- **Vue.js** - Frontend JavaScript framework
- **MySQL** - Database management
- **Vuex** - State management
- **Vue Router** - Client-side routing
- **Axios** - HTTP client
- **Bootstrap/Tailwind** - UI styling

## Project Structure

```
Shop-App-Laravel-Vue/
├── app/
│   ├── Http/
│   ├── Models/
│   └── Services/
├── resources/
│   ├── js/
│   │   ├── components/
│   │   ├── views/
│   │   └── store/
│   └── views/
├── database/
├── routes/
└── README.md
```

## Quick Start

```bash
# Clone repository
git clone https://github.com/dawidolko/Shop-App-Laravel-Vue.git

# Navigate to project
cd Shop-App-Laravel-Vue

# Install PHP dependencies
composer install

# Install JavaScript dependencies
npm install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Run migrations
php artisan migrate

# Compile assets
npm run dev

# Start development server
php artisan serve
```

## Author

**Dawid Olko**
- GitHub: https://github.com/dawidolko

## License

This project is licensed under the MIT License - see the LICENSE file for details.