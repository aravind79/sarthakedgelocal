# SarthakEdge Local Setup Guide

This repository contains the complete source code for SarthakEdge. Follow the steps below to set up the application on your local machine.

---

## 1. Prerequisites

Ensure your local development environment has the following installed:
* **PHP 8.1 or higher** (e.g., XAMPP, WAMP, Laragon, or Laravel Herd)
* **MySQL / MariaDB**
* **Composer** (PHP Package Manager)
* **Node.js & NPM**

---

## 2. Clone the Repository

Clone this repository to your local machine:
```bash
git clone https://github.com/aravind79/sarthakedgelocal.git
cd sarthakedgelocal
```

---

## 3. Install PHP Dependencies

Run Composer to install all required PHP packages (including local tracked packages):
```bash
composer install
```

---

## 4. Setup Environment Configuration

1. Create a copy of the `.env.example` file and name it `.env`:
   * **Linux/macOS:**
     ```bash
     cp .env.example .env
     ```
   * **Windows Command Prompt:**
     ```cmd
     copy .env.example .env
     ```
   * **Windows PowerShell:**
     ```powershell
     Copy-Item .env.example .env
     ```

2. Open the `.env` file and set the following database credentials and local application URL:
   ```env
   APP_URL=http://localhost:8000

   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=sarthakedge25
   DB_USERNAME=root
   DB_PASSWORD=your_local_mysql_password
   ```
   *(Note: Set your local MySQL password in `DB_PASSWORD`. Leave it blank if there is no password).*

---

## 5. Compile Frontend Assets

Run NPM to download and compile the CSS and JS files:
```bash
npm install
npm run build
```

---

## 6. Setup Directory Structure & Bypass Setup Wizard

Git does not track empty folders, so you must recreate the missing framework storage directories. You must also create the `installed` file to bypass the installation setup wizard:

* **Linux/macOS:**
  ```bash
  mkdir -p storage/framework/views
  mkdir -p storage/framework/cache
  mkdir -p storage/framework/sessions
  mkdir -p storage/framework/cache/data
  touch storage/installed
  ```
* **Windows PowerShell:**
  ```powershell
  mkdir -Force storage/framework/views
  mkdir -Force storage/framework/cache
  mkdir -Force storage/framework/sessions
  mkdir -Force storage/framework/cache/data
  New-Item -Path storage/installed -ItemType File
  ```

---

## 7. Database Import

The application relies on a master database (for global configurations and superadmin settings) and tenant databases for individual schools.

1. **Download the Database Dumps:**
   Download the zip file containing the master and tenant SQL dumps:  
   👉 **[Download sarthakedge_databases.zip](https://sarthakedge.com/sarthakedge_databases.zip)**

2. **Import the Master Database:**
   * Open your local MySQL database manager (phpMyAdmin, TablePlus, Laragon, etc.).
   * Create a new database named **`sarthakedge25`**.
   * Import the **`sarthakedge25.sql`** file into this database.

3. **Import Tenant Databases (Optional):**
   * If you need to test a specific school locally, create a new database with the name of the school's database (e.g. `eschool_saas_9_parnikakidsville`) and import its corresponding `.sql` file from the zip.

---

## 8. Generate App Keys & Create Symlinks

Run the following Artisan commands in your terminal to finish configuration:

```bash
php artisan key:generate
php artisan storage:link
php artisan optimize:clear
```

---

## 9. Run the Local Server

Start the local PHP development server:
```bash
php artisan serve
```

You can now open your web browser and navigate to:  
👉 **`http://localhost:8000`**

Log in using the superadmin credentials from the master database!
