# Farm_management_system
# Farm Management System

## Project Overview
The **Farm Management System** is a simple SQL-based project designed to manage various operations on a farm. It helps in tracking crops, livestock, employees, and sales efficiently using a relational database.

## Features
- Add, update, and delete records for:
  - Crops
  - Livestock
  - Employees
  - Sales and purchases
- View records with simple SQL queries
- Generate basic reports for farm operations

## Database Structure
The project uses a relational database with tables like:
- `Crops` – Stores crop details (name, type, quantity, planting date, harvest date)
- `Livestock` – Stores animal details (type, age, health status)
- `Employees` – Stores employee details (name, role, contact)
- `Sales` – Stores sales details (product, quantity, price, date)

## Installation
1. Install MySQL or any SQL database.
2. Create a new database:
   ```sql
   CREATE DATABASE farm_management;
