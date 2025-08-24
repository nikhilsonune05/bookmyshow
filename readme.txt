P1 - As part of this assignment, we need to list down all the entities, their attributes and the table structures for the scenario mentioned in the previous slide. You also need to write the SQL queries required to create these tables along with few sample entries. Ensure the tables follow 1NF, 2NF, 3NF and BCNF rules.



Entities & Relationships

1. Movie
2. Language
3. Theater
4. City
5. Format
6. Time
8. Screen
7. Seat type

Taking Larger entities 1st.

1. City: Each theater belongs to a city

City (
    	city_id PK,
    	name
)

SQL: 
CREATE TABLE City (
	city_id INT AUTO_INCREMENT PRIMARY KEY,
    	name VARCHAR(100) NOT NULL
);

INSERT INTO City (city_id, name) VALUES
  (1, 'Hyderabad'),
  (2, 'Mumbai');



2. Theater: A theater is located in a city, and it has multiple screens.

Theater (
	theater_id PK,
    	name,
    	city_id FK → City.city_id,
	address
)

CREATE TABLE Theater (
	theater_id INT AUTO_INCREMENT PRIMARY KEY,
	name VARCHAR(150) NOT NULL,
	city_id INT NOT NULL,
	address VARCHAR(255)
)

INSERT INTO Theater (theater_id, name, city_id, address) VALUES
  (1, 'PVR: Nexus Mall', 1, 'Nexus Mall, Hyderabad'),
  (2, 'INOX: Phoenix', 2, 'Phoenix Mall, Mumbai');



3. Screen: A theater has multiple screens, each with seats.

Screen (
    	screen_id PK,
    	theater_id FK → Theater.theater_id,
    	name
)

CREATE TABLE Screen (
	screen_id INT AUTO_INCREMENT PRIMARY KEY,
	theater_id INT NOT NULL,
	name VARCHAR(50) NOT NULL
)

INSERT INTO Screen (screen_id, theater_id, name) VALUES
  (1, 1, 'Screen 1'),
  (2, 1, 'Screen 2'),
  (3, 2, 'Screen A');



4. SeatType: Defines types of seats (Regular, Premium, Recliner, etc.).

SeatType (
    	seat_type_id PK,
    	type_name,
    	additional_price
)

CREATE TABLE SeatType (
	seat_type_id INT AUTO_INCREMENT PRIMARY KEY,
	type_name VARCHAR(50) NOT NULL,
	additional_price DECIMAL(6,2) DEFAULT 0
)

INSERT INTO SeatType (seat_type_id, type_name, additional_price) VALUES
  (1, 'Regular', 0.00),
  (2, 'Premium', 50.00),
  (3, 'Recliner', 150.00);



5. Movie: Movies can be in multiple languages and formats.

Movie (
    	movie_id PK,
    	title,
	genre,
    	duration INT, -- minutes
    	release_date DATE
)

CREATE TABLE Movie (
	movie_id INT AUTO_INCREMENT PRIMARY KEY,
	title VARCHAR(200) NOT NULL,
	duration INT,
	genre VARCHAR(200) NOT NULL,
	release_date DATE
)


INSERT INTO Movie (movie_id, title, duration, genre, release_date) VALUES
  (1, 'Dasara', 156, 'Drama', '2023-03-30'),
  (2, 'Kisi Ka Bhai Kisi Ki Jaan', 145, 'Action', '2023-04-21'),
  (3, 'Avatar: The Way of Water', 192, 'Sci-Fi', '2022-12-16');



6. Language: A movie can be available in multiple languages.

Language (
    	language_id PK,
    	name
)

CREATE TABLE Language (
	language_id INT AUTO_INCREMENT PRIMARY KEY,
	name VARCHAR(50)	
)

INSERT INTO Language (language_id, name) VALUES
  (1, 'Telugu'),
  (2, 'Hindi'),
  (3, 'English');



7. Format: Defines projection type => 2D, 3D, IMAX, 4DX, etc

Format (
    format_id PK,
    name
)

CREATE TABLE Format (
	format_id INT AUTO_INCREMENT PRIMARY KEY,
	name VARCHAR(50)	
)

INSERT INTO Format (format_id, name) VALUES
  (1, '2D'),
  (2, '3D');



8. Show Details:
-Movie
-Screen (inside a Theater, inside a City)
-Time
-Language
-Format

Show (
    	show_id PK,
    	movie_id FK → Movie.movie_id,
    	screen_id FK → Screen.screen_id,
    	format_id FK → Format.format_id,
    	language_id FK → Language.language_id,
    	show_time DATETIME
)

CREATE TABLE Show (
	show_id INT AUTO_INCREMENT PRIMARY KEY,
	movie_id INT NOT NULL,
    	screen_id INT NOT NULL,
    	format_id INT NOT NULL,
    	language_id INT NOT NULL, 
	show_time DATETIME NOT NULL
)

INSERT INTO Show (show_id, movie_id, screen_id, format_id, language_id, show_time) VALUES
  (1, 1, 1, 1, 1, '2023-04-25 12:10:00'), -- Dasara, Screen 1, 2D, Telugu
  (2, 2, 2, 1, 2, '2023-04-25 13:00:00'), -- Kisi Ka Bhai..., Screen 2, 2D, Hindi
  (3, 2, 2, 1, 2, '2023-04-25 16:10:00'), -- repeat on Screen 2
  (4, 3, 1, 2, 3, '2023-04-25 19:20:00'), -- Avatar, Screen 1, 3D, English
  (5, 1, 3, 1, 1, '2023-04-25 17:15:00'); -- Dasara on Screen A (Theater 2)



9. Seat: A screen has seats, each belonging to a seat type.

Seat (
    	seat_id PK,
    	screen_id FK → Screen.screen_id,
    	seat_number VARCHAR(10),
    	seat_type_id FK → SeatType.seat_type_id
)

CREATE TABLE Seat (
    	seat_id INT AUTO_INCREMENT PRIMARY KEY,
    	screen_id INT NOT NULL,
    	seat_number VARCHAR(10) NOT NULL,
    	seat_type_id INT NOT NULL
)

INSERT INTO Seat (seat_id, screen_id, seat_number, seat_type_id) VALUES
  (1, 1, 'A1', 1),
  (2, 1, 'A2', 1),
  (3, 1, 'B1', 2),
  (4, 1, 'R1', 3),
  (5, 2, 'A1', 1),
  (6, 3, 'A1', 1);



10. Booking 

Booking (
    	booking_id PK,
    	show_id FK → Show.show_id,
    	user_id,  
    	booking_time DATETIME,
    	total_price DECIMAL(10,2)
)

CREATE TABLE Booking (
    	booking_id INT AUTO_INCREMENT PRIMARY KEY,
    	show_id INT NOT NULL,
    	user_id INT,
    	booking_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    	total_price DECIMAL(10,2) NOT NULL
)

INSERT INTO Booking (booking_id, show_id, user_id, booking_time, total_price) VALUES
  (1, 1, 101, '2023-04-20 10:00:00', 120.00),
  (2, 2, 102, '2023-04-22 11:00:00', 200.00);



11. BookingSeat: Many-to-many: Booking contains multiple seats.

BookingSeat (
    	booking_seat_id PK,
    	booking_id FK → Booking.booking_id,
    	seat_id FK → Seat.seat_id,
    	price DECIMAL(10,2)
)

CREATE TABLE BookingSeat (
    	booking_seat_id INT AUTO_INCREMENT PRIMARY KEY,
    	booking_id INT NOT NULL,
    	seat_id INT NOT NULL,
    	price DECIMAL(10,2) NOT NULL
)

INSERT INTO BookingSeat (booking_seat_id, booking_id, seat_id, price) VALUES
  (1, 1, 1, 120.00),  -- booking 1 reserved seat A1 (screen 1)
  (2, 2, 5, 100.00);  -- booking 2 reserved seat A1 (screen 2)


Relationship Summary:

City => Theater => Screen => Seat
Movie + Language + Format + Screen + Time => Show
Show => Booking => BookingSeat 


P2 - Write a query to list down all the shows on a given date at a given Theater along with their respective show timings:

SELECT 
    t.name AS theater_name,
    m.title AS movie_title,
    s.show_time
FROM Show
JOIN Movie m ON s.movie_id = m.movie_id
JOIN Screen sc ON s.screen_id = sc.screen_id
JOIN Theater t ON sc.theater_id = t.theater_id
WHERE t.name = 'PVR: Nexus Mall'
  AND DATE(s.show_time) = '2023-04-25'
ORDER BY s.show_time;