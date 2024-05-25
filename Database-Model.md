# this application use a mysql instance

![database model](https://raw.githubusercontent.com/SamuelPatrickMeneses/LojaDecamisetasPHP/main/.github/wiki/images/db_model.svg)

## Table description

### Users Table:  
Stores user information including their ID, username, password, email, phone number, notification settings, last login timestamp, time zone offset, and tax ID. It has indexes on email and username for efficient retrieval.  

### Admins Table:  
 Similar to the Users table but specifically for administrators, containing their ID, username, and password.

### Products Table:  
 Holds data about the products available in the platform, including their ID, title, description, price, and status. It has an index on the product title.

### Grids Table:  
 Describes different product variants such as size, color, label, and gender.

### Product Variants Table:  
 Associates products with their corresponding variants, specifying the price, stock quantity, and status.

### Images Table:  
 Stores images associated with products and variants.

### Orders Table:  
 Manages orders made by users, recording details like order ID, user ID, total amount, status, payment gateway ID, timestamp, time zone offset, and number of installments.

### Order Items Table:  
 Contains information about items included in each order, including the order item ID, order ID, product ID, variant ID, quantity, and price.

### Carts Table:  
 Tracks the contents of users' shopping carts, storing the user ID, total amount, and item count.

### Cart Items Table:  
 Similar to Order Items but specifically for items in the shopping cart.

### Addresses Table:  
 Stores user addresses with fields for street, number, complement, locality, city, region, postal code, and country.

### API Public Key Table:  
 Keeps track of public keys used for API authentication, including the key ID, text, and creation timestamp.