### User Registration

Description:
Allows a guest to create a new account in the system in order to access rental features.

Actors:
- Guest


### User Authentication

Description:
Allows users to log into the system and access features available for registered accounts.

Actors:
- Registered Customer
- Worker
- Administrator


### Rent a Movie

Description:
Allows customers to rent a movie from the catalog if it is available.

Actors:
- Registered Customer
- Worker
- Administrator



### Return a Moview

Description:
Allows rented movies to be returned and marked as available again in the system.

Actors:
- Registered Customer
- Worker
- Administrator


### View Rental History

Description: 
Allows users to view the history of movies they have previously rented.

Actors:
- Registered Customer
- Worker
- Administrator


### Manage Movie Catalog

Description:
Allows authorized staff to add new movies, update movie information, or remove movies from the catalog.

Actors:
- Worker
- Administrator



### Manage User Accounts

Description:
Allows administrators to view, manage, or restrict user accounts within the system.

Actors:
- Administrator


### Update Movie Availability

Description: 
Allows staff members to update the availability status of movies when they are rented or returned.

Actors:
- Worker
- Administrator


### Handle Rental Issues

Description:
Allows staff members to assist customers with problems related to rentals, such as incorrect returns, damaged copies, or billing issues. Communication with customers is handled outside the system (e.g., via email), while staff can review rental records and update the rental or movie copy status if needed.

Actors:
- Worker
- Administrator


### Manage Movie Copies

Description:
Allows staff to manage individual physical copies of movies. Each copy has a unique identifier that can be used for tracking, such as a generated code or barcode placed on the physical copy.

Actors:
- Worker
- Administrator
