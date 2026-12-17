# Razer-Store-Web-application

A Razer themed shop made with plain PHP and MySQL. It is a practice project and has no link with Razer.

## What works

- Register and login, with hashed passwords in MySQL
- Store page where you can add the mouse, keyboard and headset to the cart
- Cart with quantities and total, kept in the PHP session
- PC, console and mobile pages. These are display only for now, their Add to Cart button opens the cart but does not add the item
- Checkout form and thank you page. This part is only a demo: no payment is taken and the order is not saved, so don't enter a real card.

## Stack

PHP (PDO), MySQL, HTML, CSS, some JavaScript.

## How to run

1. Install [XAMPP](https://www.apachefriends.org/download.html) and start `Apache` and `MySQL`.
2. Put the project files in `C:\xampp\htdocs`.
3. Open `http://localhost/phpmyadmin` and run this:

   ```sql
   CREATE DATABASE website_commerce;
   USE website_commerce;

   CREATE TABLE users (
     id INT AUTO_INCREMENT PRIMARY KEY,
     name VARCHAR(100) NOT NULL,
     username VARCHAR(50) NOT NULL UNIQUE,
     email VARCHAR(100) NOT NULL UNIQUE,
     password VARCHAR(255) NOT NULL
   );
   ```

4. Go to `http://localhost/shop.php`.
