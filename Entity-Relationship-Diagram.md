### ENTITIES
1.  Movie - represents a film available for rental.
>  Attributes:
* Id
* Title
* Description
* ReleaseYear
* GenreId
* PricePerDay
***
2. Rental - represents a rental transaction linking a user to a physical movie copy.
>  Attributes:
* Id
* UserId
* MoviePhysicalCopyId
* RentalDate
* DueDate
* ReturnDate
* TotalPrice
***
3. User - represents any registered person in the system (Registered Customer, Worker, Administrator).
>  Attributes:
* Id
* Name
* Email
* Password
* Role
* DateRegistered
***
4. MoviePhysicalCopy - Represents a physical copy of a movie (e.g., DVD or Blu-ray) that can be rented.
Each copy has a unique barcode used for tracking and scanning in the store.
>  Attributes:
* Id
* MovieId
* CopyNumber
* Status (Available, Rented, Lost, Damaged)
***
5. Genre - Represents the relationship between movies and genres, since a movie can belong to multiple genres.
>  Attributes:
* Id
* Name


### References
1. A User can have multiple Rentals – One-to-Many
2. A Rental references a single MoviePhysicalCopy – Many-to-One
3. A Movie can have multiple MoviePhysicalCopy – One-to-Many
4. A Movie belongs to a multiple Genres – Many-to-Many
5. A Genre can include multiple Movies – Many-to-Many

### Assumptions
1. All users (Customer, Worker, Admin) are stored in the same table; roles determine permissions.
2. Each MoviePhysicalCopy represents an individual physical copy of a movie.
3. Each copy has a unique barcode that can be scanned in the store when renting or returning movies.
4. Rentals are linked to a MovieCopy, not directly to the Movie.
5. Workers update the status of MovieCopies when processing rentals or returns.



```
Table user {
  id integer [pk]
  name varchar
  email varchar
  password varchar
  role varchar
  date_registered timestamp
}

Table genre {
  id integer [pk]
  name varchar
}

Table movie {
  id integer [pk]
  title varchar
  description text
  release_year integer
  genre_id integer 
  price_per_day decimal
}

Table moviephysicalcopy {
  id integer [pk]
  movie_id integer
  barcode integer
  status varchar
}

Table rental {
  id integer [pk]
  user_id integer 
  movie_physical_copy_id integer
  rental_date timestamp
  due_date timestamp
  return_date timestamp
  total_price decimal
}

Table moviegenre {
  movie_id integer
  genre_id integer
}

Ref: rental.user_id > user.id
Ref: rental.movie_physical_copy_id > moviephysicalcopy.id
Ref: moviephysicalcopy.movie_id > movie.id
Ref: moviegenre.movie_id > movie.id
Ref: moviegenre.genre_id > genre.id


Records user(id, name, email, password, role, date_registered) {
  0, 'Alice Smith', 'alice@example.com', 'hashed_password_1', 'Admin', '2026-01-01'
  1, 'Bob Johnson', 'bob@example.com', 'hashed_password_2', 'Worker', '2026-01-10'
  2, 'Candice Lee', 'candice@example.com', 'hashed_password_3', 'Customer', '2026-02-05'
  3, 'David Brown', 'david@example.com', 'hashed_password_4', 'Customer', '2026-02-20'
}

Records genre(id, name) {
  0, 'Action'
  1, 'Comedy'
  2, 'Drama'
  3, 'Sci-Fi'
}

Records movie(id, title, description, release_year, genre_id, price_per_day) {
  0, 'The Action Movie', 'High-octane adventure', 2022, 0, 5.99
  1, 'Funny Moments', 'A hilarious comedy', 2021, 1, 4.99
  2, 'Dramatic Life', 'A touching drama', 2020, 2, 3.99
  3, 'Future World', 'Sci-Fi epic', 2023, 3, 6.99
}


Records moviegenre(movie_id, genre_id) {
  0, 0
  0, 3
  1, 1
  2, 2
  3, 3
}

Records moviephysicalcopy(id, movie_id, barcode, status) {
  0, 0, 'DVD-ACT-0001', 'Available'
  1, 0, 'DVD-ACT-0002', 'Rented'
  2, 1, 'DVD-COM-0001', 'Available'
  3, 2, 'DVD-DRA-0001', 'Available'
  4, 3, 'DVD-SF-0001', 'Available'
}

Records rental(id, user_id, movie_physical_copy_id, rental_date, due_date, return_date, total_price) {
  0, 2, 1, '2026-03-01', '2026-03-08', NULL, 5.99
  1, 3, 0, '2026-03-05', '2026-03-12', NULL, 5.99
}
```

<img width="1342" height="756" alt="Untitled" src="https://github.com/user-attachments/assets/f72ef5c3-bc4f-4490-855f-c12c74894c0f" />
