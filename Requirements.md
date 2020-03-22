# Shortcuts
- [Glossary](#glossary)
- [1. Functional Requirements](#1-functional-requirements)
    - [1.1. User Requirements](#11-user-requirements)
    - [1.2. System Requirements](#12-system-requirements)
- [2. Non-Functional Requirements](#2-non-functional-requirements)
    - [2.1. Availability](#21-availability)
    - [2.2. Reliability](#22-reliability)
    - [2.3. Security](#23-security)
    - [2.4. Response](#24-response)
    - [2.5. Privacy](#25-privacy)
# Glossary
* **Valid payment information** TODO.
* **Modern Web Browsers** TODO
* **Semantic Search** TODO
* **Admin:** A type of user who has special privileges to maintain the order of the e-commerce platform. 
* **Customer:** A person/profile who buys goods using the e-commerce platform. A customer must be logged-in and has specific privileges.
* **Dockerize** Contain all software in a folder such that everything the program uses is contained in that folder. This eases portability.
* **Guest:** A type of user who is not logged-in and has the following privileges: searching products and vendors, filtering through products, reading comments.
* **List:** A list of items on the platform that a customer is interested in but is not ready to purchase them yet.
* **Order Processing:** A sequence of processes starting from the customer creating an order request and ending at customer receiving the order.
* **Shopping Cart:** A list of items on the platform that contains the goods selected by a customer or a guest for purchase until the transaction is completed. 
* **Transaction:** A financial interchange of money for goods between a vendor and a customer, completion of payment for goods.
* **User:** A person or profile who uses or operates on the e-commerce platform. A user may or may not be logged-in. It can be of type customer, vendor, guest or admin.
* **Vendor:** A person/profile who sells goods using the e-commerce platform. A seller must be logged-in and has some specific privileges.


# 1. Functional Requirements
## 1.1. User Requirements

### 1.1.1. Sign Up
* **1.1.1.1.** Guests shall be able to sign up by providing their email address, name, surname and by also providing a valid username-password pair.
* **1.1.1.2.** Guests shall be able to sign up either as a vendor or a customer.
* **1.1.1.3.** Guests who want to register as a vendor are expected to specify the location of their store(s) through Google Maps as well as the specifications specified at **1.1.1.1.**.
* **1.1.1.4.** Guests should be able to sign up with their Google account.
* **1.1.1.5.** Users shall be able to delete their accounts.
* **1.1.1.6**  In order to fulfill the registration process, users shall verify their email addresses and aggreeing the Bazaar contract, a contract where users approve to the legal terms of the website.

### 1.1.2. Sign In
* **1.1.2.1.** Customers and vendors shall be able to sign in with their email address and password.
* **1.1.2.2.** Customers and vendors should be able to sign in with their Google account if they have signed up via their Google account.

### 1.1.3. Social Interactions and Communication
* **1.1.3.1.** Customers shall be able to communicate with vendors via a direct messaging system. Vendors shall be able to receive the messages and answer the customers.
* **1.1.3.2.** Customers shall be able to start a conversation with the vendor of a certain product from that product’s page, whether it is before customer buys the product or after the product has been ordered and delivered.
* **1.1.3.3.**  Customers and vendors shall be able to see and manage their direct messages on the ‘Messages’ page.

### 1.1.4. Products
* **1.1.4.1.** Guests, admins, vendors and customers shall be able to display a product’s page including the following information: image, label, brand, price, vendor info, stock status, comments, rating.
* **1.1.4.2.** Customers shall be able to comment on the products they have ordered.
* **1.1.4.3.** Customers shall be able to rate the products they have ordered.

### 1.1.5. Categories
* **1.1.5.1.** Guests, admins, vendors and customers shall be able to discover the categories.
* **1.1.5.2.** Guests, admins, vendors and customers shall be able to search for products in the given category and filter/sort a category.

### 1.1.6. Search
* **1.1.6.1.** Guests, admins, vendors and customers shall be able to search for products by their name, label or brand.
* **1.1.6.2.** Guests, admins, vendors and customers shall be able to filter searched products based on several properties: average customer review, brand, vendor, price range.
* **1.1.6.3.** Guests, admins, vendors and customers shall be able to sort searched products based on several properties: bestsellers, newest arrivals, price, average customer review, number of comments, ratings.
* **1.1.6.4.** Guests, admins, vendors and customers shall be able to search for vendors by vendors' name and location.

### 1.1.7. Lists
* **1.1.7.1.** Customers shall be able to create private lists.
* **1.1.7.2.** Customers shall be able to name, edit and delete a list.
* **1.1.7.3.** Customers shall be able to add a product to a list.
* **1.1.7.4.** Customers shall be able to search for products in a list and filter/sort the lists.

### 1.1.8. Cart
* **1.1.8.1.** Customers shall be able to add products to their cart.
* **1.1.8.2.** Customers shall be able to remove the products from their cart.
* **1.1.8.3.** Customers shall be able to change the amount of products in their cart.

### 1.1.9. Buying
* **1.1.9.1.** Customers shall be able to buy the products in their cart by proceeding to the ‘Payment’ page.
* **1.1.9.2.** Customers shall provide valid **payment information** and shipping address in order to complete the payment.
* **1.1.9.3.** Customers should be able to save their payment and shipping information for future use. These information are private, can be seen only by the customer.
* **1.1.9.4.** Customers should be able to select their address as the shipping address.

### 1.1.10. Vendor Profile
* **1.1.10.1.** Vendors shall have a profile page that provides all sufficient information about the vendor: name, address(es), products, rating, comments made to their products.
* **1.1.10.2.** Guests, admins, vendors and customers shall be able to see all the products of the vendor in his profile.
* **1.1.10.3.** Guests, admins, vendors and customers shall be able to reach a certain product page via the vendor’s profile.

### 1.1.11. Selling
* **1.1.11.1.** Vendors shall be able to put their products on their profile by providing all the information which is given to the customers and which is displayed on the product’s page.
* **1.1.11.2.** Vendors shall be able to receive an order with all sufficient information: customer name, address and product IDs.

### 1.1.12. Orders (Customers)
* **1.1.12.1.** Customers shall have an ‘Orders’ page. On this page, customers shall be able to follow their orders.
* **1.1.12.2.** Customers shall be able to see their active orders with the following information: order id; products with their image, their label, their price, and the vendors; total price; order time; estimated delivery time.
* **1.1.12.3.** Customers shall be able to cancel their active orders.
* **1.1.12.4.** Customers shall be able to see their delivered orders with such details: 
    - Order ID, date and current status.
    - Product ID, name, label, price, picture, vendor etc.
* **1.1.12.5.** Customers shall be able to return their delivered orders when an approved reason is specified.

### 1.1.13. Orders (Vendors)
* **1.1.13.1.** Vendors shall have an ‘Orders’ page where vendors shall be able to see their active and delivered orders with such details: 
    - Order ID, date and current status.
    - Product ID, name, label, price, picture, vendor etc.
* **1.1.13.2.** Vendors should be able to modify the order status as ‘in preparation’,‘cancelled’ ,‘shipped’ and ‘delivered’.
* **1.1.13.3.** Vendors should be able to cancel an order during the order processing stage in case of a problem.
* **1.1.13.4.** Vendors shall be able to communicate with the platform admins about a certain order.

### 1.1.14. Notification
* **1.1.14.1.** Customers shall be able to choose to get notifications for price changes of a certain product.
* **1.1.14.2.** Customers shall be able to set alerts for a certain price of a certain product. Customers shall be notified if the price of that product goes below the chosen amount.

### 1.1.15. Admin Panel
* **1.1.15.1.** Admins shall have an admin panel to administrate the platform where he can:
    - ban users.
    - delete comments.
    - communicate with other users if needed.
    - see ongoing transactions(Orders)
* **1.1.15.2.** Admins shall be able to communicate with vendors about orders. 

## 1.2. System Requirements
 
### 1.2.1. Searching/ Filtering/ Sorting
* **1.2.1.1.** The system shall let guests, admins and customers search for products by the properties: label, brand, price.
* **1.2.1.2.** The system shall let guests, admins, vendors and customers search for vendors the properties: name, location.
* **1.2.1.3.** The system shall support **semantic search**, which is used for finding semantically similar products and vendors based on the context information.
* **1.2.1.4.** The system shall let guests, admins, vendors and customers filter the searched products or the products of a certain category. The filtering shall be based on several properties:
    - Average customer review.
    - Brand.
    - Vendor.
    - Price range.
* **1.2.1.5.** The system shall let guests, admins, vendors and customers sort the searched products or the products of a certain category. The sorting shall be based on several properties: bestsellers, newest arrivals, price, average customer reviews, number of comments, rating.
 
 
### 1.2.2. Transaction
* **1.2.2.1.** The system shall support transactions from customers’ banking account to the sellers’ account.
* **1.2.2.2.** The system shall provide a secure medium for the transactions.
 
### 1.2.3. Recommendation
* **1.2.3.1.** The system shall be able to give recommendations to customers based on their search and order history.
 
### 1.2.4. Notification
* **1.2.4.1.** The system shall be able to notify the customers for the price changes of products that they wish to get notified.
* **1.2.4.2.** The system shall be able to notify the customers if a product they ordered is out of stock or the order is cancelled for any other reason.
* **1.2.4.3.** The system shall be able to notify the vendors if an active order to buy their product is cancelled by the customer.
* **1.2.4.4.** The system shall be able to notify the vendors if admins report a problem about selling 
 
### 1.2.5. Interactions
* **1.2.5.1.** The system shall let customers and vendors communicate via direct messaging mechanism.
* **1.2.5.2.** The system shall provide a messaging mechanism for vendors to communicate with admins about an order or a product.

# 2. Non-Functional Requirements

### **2.1.** Availability
* **2.1.1.** The platform shall work as a web site via **modern web browsers**.
* **2.1.2.** The platform should be available for use as an Android application.
* **2.1.3.** The platform should be in English.
* **2.1.4.** The platform should be deployed on Amazon EC2 server

### **2.2.** Reliability
* **2.2.1.** Unless intentionally shut down, the system shall be able to run 24/7.
* **2.2.2.** The platform shall use a dedicated server, be portable and **dockerized**.
* **2.2.3.** The server shall be able to scale if necessary.
* **2.2.4.** The server shall additionally backup user data every 24 hours.

### **2.3.** Security
* **2.3.1.** All website interactions shall use **SSL**.
* **2.3.2.** All money transactions shall use **3-D Secure**.
* **2.3.3.** All user data, especially username-password shall be encrypted.
* **2.3.4.** Admins shall be able to keep track of transaction in case of a problem

### **2.4.** Response
* **2.4.1.** The server should respond to every request under 5 seconds.
* **2.4.2.** The server should be able to handle up to 100 requests every minute.

### **2.5.** Privacy
* **2.5.1.**  The platform should follow the rules defined by [GDPR](https://gdpr-info.eu/) and [KVKK](https://kvkk.gov.tr/) in terms of collecting and storing any personal information, contact information, copyrighted contents and everything related to these paradigms.
* **2.5.2.** The platform should follow the standards introduced by the [World Wide Web Consortium (W3C)](https://www.w3.org/standards/), as well as the W3C Activity Streams Protocol.
* **2.5.3.** Users should be able to read privacy policy and they must accept it for using the platform

 

