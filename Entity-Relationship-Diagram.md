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
2. Rental - represents a rental transaction linking a user to a movie copy.
>  Attributes:
* Id
* UserId
* MovieCopyId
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
4. MovieCopy - represents a physical or digital copy of a movie that can be rented.
>  Attributes:
* Id
* MovieId
* CopyNumber
* Status(Available, Rented)
***
5. Genre - represents the category or genre of movies.
>  Attributes:
* Id
* Name


### References
1. A User can have multiple Rentals – One-to-Many
2. A Rental references a single MovieCopy – Many-to-One
3. A Movie can have multiple MovieCopies – One-to-Many
4. A Movie belongs to a single Genre – Many-to-One
5. A MovieCopy belongs to a single Movie – Many-to-One

### Assumptions
1. All users (Customer, Worker, Admin) are stored in the same table; roles determine permissions.
2. Each MovieCopy represents an individual copy, allowing multiple rentals of the same Movie.
3. Rentals are linked to a MovieCopy, not directly to the Movie.
4. Workers update the status of MovieCopies when processing rentals or returns.



```Table user {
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

Table moviecopy {
  id integer [pk]
  movie_id integer
  copy_number integer
  status varchar
}

Table rental {
  id integer [pk]
  user_id integer 
  movie_copy_id integer
  rental_date timestamp
  due_date timestamp
  return_date timestamp
  total_price decimal
}



Ref rental: rental.user_id > user.id // many-to-one
Ref rental: rental.movie_copy_id > moviecopy.id // many-to-one
Ref moviecopy: moviecopy.movie_id > movie.id // many-to-one
Ref movie: movie.genre_id > genre.id //  many-to-one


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

Records moviecopy(id, movie_id, copy_number, status) {
  0, 0, 1, 'Available'
  1, 0, 2, 'Rented'
  2, 1, 1, 'Available'
  3, 2, 1, 'Available'
  4, 3, 1, 'Available'
}

Records rental(id, user_id, movie_copy_id, rental_date, due_date, return_date, total_price) {
  0, 2, 1, '2026-03-01', '2026-03-08', NULL, 5.99
  1, 3, 0, '2026-03-05', '2026-03-12', NULL, 5.99
}```

<img width="1037" height="650" alt="Untitled" src="https://github.com/user-attachments/assets/08b44297-0eb8-4e86-9851-604efb0f58b1" />