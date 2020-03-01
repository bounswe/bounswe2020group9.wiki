# Shortcuts
- [Glossary](https://github.com/bounswe/bounswe2020group9/wiki/Requirements#glossary)
- [Functional Requirements](https://github.com/bounswe/bounswe2020group9/wiki/Requirements#1-functional-requirements)
    - [User Requirements](https://github.com/bounswe/bounswe2020group9/wiki/Requirements#11-user-requirements)
    - [System Requirements](https://github.com/bounswe/bounswe2020group9/wiki/Requirements#12-system-requirements)
- [Non-Functional Requirements](https://github.com/bounswe/bounswe2020group9/wiki/Requirements#2-non-functional-requirements)
    - [Availability](https://github.com/bounswe/bounswe2020group9/wiki/Requirements#21-availability)
    - [Reliability](https://github.com/bounswe/bounswe2020group9/wiki/Requirements#22-reliability)
    - [Security](https://github.com/bounswe/bounswe2020group9/wiki/Requirements#23-security)
    - [Response](https://github.com/bounswe/bounswe2020group9/wiki/Requirements#24-response)
    - [Annotation](https://github.com/bounswe/bounswe2020group9/wiki/Requirements#25-annotation)
# Glossary
* **Admin:** A type of user who has special privileges to maintain the order of the e-commerce platform. 
* **Customer:** A person/profile who buys goods using the e-commerce platform. A customer must be logged-in and has specific privileges.
* **Dockerize** Contain all software in a folder such that everything the program uses is contained in that folder. This eases portability.
* **Guest:** A type of user who is not logged-in and has the following privileges: searching products and vendors, filtering through products, reading comments. 
* **Order Processing:** A sequence of processes starting from the customer creating an order request and ending at customer receiving the order.
* **Shopping Cart:** A list of items on the platform that contains the goods selected by a customer or a guest for purchase until the transaction is completed. 
* **Transaction:** A financial interchange of money for goods between a vendor and a customer, completion of payment for goods.
* **User:** A person or profile who uses or operates on the e-commerce platform. A user may or may not be logged-in. It can be of type customer, vendor, guest or admin.
* **Vendor:** A person/profile who sells goods using the e-commerce platform. A seller must be logged-in and has some specific privileges.
* **Wishlist:** A list of items on the platform that a customer is interested in but is not ready to purchase them yet.


# 1. Functional Requirements
## 1.1. User Requirements
<!---
Commented out for now
In this project, different types of users exist. There are customers who wish to buy products, sellers who wish to sell their products, guests who wish to see the products and sellers without signing in, and admins. The platform should have different functionalities for different types of users. For the requirements below, if it is not specified as customer/vendor/guest/admin, "users" stand for both the customers and vendors, i.e. it is used to state the functionalities that are common for both parties.
-->

### 1.1.1. Sign Up
* **1.1.1.1.** Guests shall be able to sign up by providing their email address, name, surname and by also providing a valid username-password pair. In order to fulfill the registration process, users shall verify their email addresses.
* **1.1.1.2.** Guests shall be able to sign up either as a vendor or a customer.
* **1.1.1.3.** Guests who want to register as a vendor are also be expected to specify the location of their store through Google Maps.
* **1.1.1.4.** Guests should be able to sign up with their Google account.

### 1.1.2. Sign In
* **1.1.2.1.** Users shall be able to sign in with their email address and password.
* **1.1.2.2.** Users should be able to sign in with their Google account if they have signed up via their Google account.

### 1.1.3. Social Interactions and Communication
* **1.1.3.1.** Customers shall be able to communicate with vendors via a direct messaging system. Vendors shall be able to receive the messages and answer the customers.
* **1.1.3.2.** Customers should be able to start a conversation with the vendor of a certain product from that product’s page.
* **1.1.3.3.**  Users shall be able to see and manage their direct messages on the ‘Messages’ page.

### 1.1.4. Products
* **1.1.4.1.** Customers and guests shall be able to display a product’s page including the following information: image, label, brand, price, vendor info, stock status, comments, rating and price.
* **1.1.4.2.** Customers shall be able to comment on the products.
* **1.1.4.3.**  Customers shall be able to rate the products.

### 1.1.5. Categories
* **1.1.5.1.** Customers shall be able to discover the categories.
* **1.1.5.2.** Customers shall be able to search for products in the given category and filter/sort a category.

### 1.1.6. Search
* **1.1.6.1.** Customers shall be able to search for products by their name, label or brand.
* **1.1.6.2.** Customers shall be able to filter searched products based on several properties: average customer review, brand, vendor, price range.
* **1.1.6.3.** Customers shall be able to sort searched products based on several properties: bestsellers, newest arrivals, price, average customer review, number of comments, ratings.
* **1.1.6.4.** Customers shall be able to search for vendors by vendors' name and location.

### 1.1.7. Lists
* **1.1.7.1.** Customers shall be able to create private lists.
* **1.1.7.2.** Customers shall be able to name, edit and delete a list.
* **1.1.7.3.** Customers shall be able to add a product to a list.
* **1.1.7.4.** Customers should be able to search for products in a list and filter/sort the lists.

### 1.1.8. Cart
* **1.1.8.1.** Customers shall be able to add products to their cart.
* **1.1.8.2.** Customers shall be able to remove the products from their cart.
* **1.1.8.3.** Customers should be able to change the amount of products in their cart.

### 1.1.9. Buying
* **1.1.9.1.** Customers shall be able to buy the products in their cart by proceeding to the ‘Payment’ page.
* **1.1.9.2.** Customers shall provide valid payment information and shipping address in order to complete the payment.
* **1.1.9.3.** Customers should be able to select their address as the shipping address.

### 1.1.10. Vendor Profile
* **1.1.10.1.** Vendors shall have a profile page that provides all sufficient information about the vendor: name, address, products.
* **1.1.10.2.** Customers and guests shall be able to see all the products of the vendor in his profile. And they shall be able to reach a certain product page via the vendor’s profile.

### 1.1.11. Selling
* **1.1.11.1.** Vendors shall be able to put their products on their profile by providing all the information which is given to the customers and which is displayed on the product’s page.
* **1.1.11.2.** Vendors shall be able to receive an order with all sufficient information: customer name, address and product IDs.

### 1.1.12. Recommendations
* **1.1.12.1.** Customers shall be able to get recommendations based on their interactions on the platform.

### 1.1.13. Orders (Customers)
* **1.1.13.1.** Customers shall have an ‘Orders’ page. On this page, customers shall be able to follow their orders.
* **1.1.13.2.** Customers shall be able to see their active orders with the following information: order id; products with their image, their label, their price, and the vendors; total price; order time; estimated delivery time.
* **1.1.13.3.** Customers shall be able to cancel their active orders.
* **1.1.13.4.** Customers shall be able to see their delivered orders with the following information: order id; products with their image, their label, their price, and the vendors; total price; order time; delivery time.
* **1.1.13.5.** Customers shall be able to return their delivered orders.

### 1.1.14. Orders (Vendors)
* **1.1.14.1.** Vendors shall have an ‘Orders’ page. In this page, vendors shall be able to see their active orders with the following information: order id; products with their image, their label/id, their price; total price; order time.
* **1.1.14.2.** Vendors should be able to modify the order status as ‘in preparation’,‘cancelled’ ,‘shipped’ and ‘delivered’.
* **1.1.14.3.** Vendors shall be able to cancel an order during the order processing stage in case of a problem.
* **1.1.14.4.** Vendors shall be able to see their delivered orders with the information of the orders: order id; products with their image, their label/id, their price; total price; order time.
* **1.1.14.5.** Vendors shall be able to communicate with the platform admins about a certain order.

### 1.1.15. Notification
* **1.1.15.1.** Customers shall be able to choose to get notifications for price changes of a certain product.
* **1.1.15.2.** Customers shall be able to set alerts for a certain price of a certain product. Customers shall be notified if the price of that product goes below the chosen amount.

### 1.1.16. Admin Panel
* **1.1.16.1.** Admins shall have an admin panel to administrate the platform.
* **1.1.16.2.** Admins shall be able to communicate with vendors about orders. 

## 1.2. System Requirements
 
### 1.2.1. Searching/ Filtering/ Sorting
* **1.2.1.1.** The system shall let users search for products by all the properties given in the product pages.
* **1.2.1.2.** The system shall let users search for vendors by all the properties given in the vendor profiles.
* **1.2.1.3.** The system shall support semantic search, which is used for finding semantically similar products and vendors based on the context information.
* **1.2.1.4.** The system shall let users filter the searched products or the products of a certain category. The filtering shall be based on several properties: average customer review, brand, vendor, and price range.
* **1.2.1.5.** The system shall let users sort the searched products or the products of a certain category. The sorting shall be based on several properties: bestsellers, newest arrivals, price, average customer reviews, number of comments, rating.
 
 
### 1.2.2. Transaction
* **1.2.2.1.** The system shall support transactions from customers’ banking account to the sellers’ account.
* **1.2.2.2.** The system shall provide a secure medium for the transactions.
 
### 1.2.3. Recommendation
* **1.2.3.1.** The system shall be able to give recommendations to the customers based on their interactions on the platform.
 
### 1.2.4. Notification
* **1.2.4.1.** The system shall be able to notify the customers for the price changes of products that they wish to get notified.
* **1.2.4.2.** The system shall be able to notify the customers if a product they ordered is out of stock or the order is cancelled for any other reason.
* **1.2.4.3.** The system shall be able to notify the vendors if an active order to buy their product is cancelled by the customer.
* ** 1.2.4.4.** The system shall be able to notify the vendors if admins report a problem about selling 
 
### 1.2.5. Interactions
* **1.2.5.1.** The system shall let customers and vendors communicate via direct messaging mechanism.
* **1.2.5.2.** The system shall provide necessary means for users to get administrator assistance.


# 2. Non-Functional Requirements

### **2.1.** Availability
* **2.1.1.** The platform shall work as a web site via **modern web browsers**.
* **2.1.2.** The platform should be available for use as an iOS/Android application.
* **2.1.3.** The platform shall be based upon english.

### **2.2.** Reliability
* **2.2.1.** Unless intentionally shut down, the system should be able to run 24/7.
* **2.2.2.** The platform should use a dedicated server, be portable and **dockerized**.
* **2.2.3.** The server should be able to scale if necessary.
* **2.2.4.** The server should additionally backup user data every hour.

### **2.3.** Security
* **2.3.1.** All website interactions shall use **SSL**.
* **2.3.2.** All money transactions shall use **3-D Secure**.
* **2.3.3.** All user data, especially username-password shall be encrypted.
* **2.3.4.** Admins can keep track of transaction in case of a problem

### **2.4.** Response
* **2.4.1.** The server should respond to every request under 5 seconds.
* **2.4.2.** The server should be able to handle up to 100 requests every minute.

### **2.5.** Annotation
* **2.5.1.**  The platform should follow the rules defined by GDPR and KVKK in terms of collecting and storing any personal information, contact information, copyrighted contents and everything related to these paradigms.
* **2.5.2.** The platform should follow the standards introduced by the World Wide Web Consortium (W3C), as well as the W3C Activity Streams Protocol.


 

