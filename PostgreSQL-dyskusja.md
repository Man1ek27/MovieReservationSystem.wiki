Integracja PostgreSQL z projektem – jak by to wyglądało?

***

Integracja będzie polegała na tym, że zamiast przechowywać obiekty w pamięci (np. List<Movie> movies w MovieService), będziemy je zapisywać i odczytywać z bazy danych PostgreSQL. Będzie to wymagało stworzenia warstwy dostępu do danych (Data Access Layer - DAL) lub repozytoriów dla każdej głównej encji (Movie, User, Booking, Show, etc.).

Główne etapy integracji:

Stworzenie schematu bazy danych: Musisz zaprojektować tabele w PostgreSQL, które będą odpowiadały Twoim klasom Java (np. movies, users, bookings, shows, screens, theatres, seats, rows, admins, booked_seats). Będziesz musiał uwzględnić relacje między nimi (klucze obce).

Przykład tabeli movies:
SQL

`CREATE TABLE movies (`
    `movie_id SERIAL PRIMARY KEY,`
    `title VARCHAR(255) NOT NULL,`
    `description TEXT,`
    `language VARCHAR(50),`
    `genre VARCHAR(100),`
    `duration_minutes INT,`
    `release_date DATE,`
    `poster_url VARCHAR(255),`
    `audio_type VARCHAR(50)`
`);`
Przykład tabeli screens (uwzględniając rows i shows):
SQL

`CREATE TABLE screens (`
    `screen_id SERIAL PRIMARY KEY,`
    `name VARCHAR(100) NOT NULL,`
    `capacity INT NOT NULL,`
    `theatre_id INT NOT NULL,`
    `-- FOREIGN KEY (theatre_id) REFERENCES theatres(theatre_id) -- Zakładając, że masz tabelę theatres`
`);`

`CREATE TABLE rows_in_screen (`
    `row_id INT NOT NULL, -- To będzie rowId z klasy Row`
    `screen_id INT NOT NULL,`
    `PRIMARY KEY (row_id, screen_id),`
    `FOREIGN KEY (screen_id) REFERENCES screens(screen_id)`
    `-- Możesz też chcieć bardziej szczegółowo modelować rzędy i siedzenia`
`);`

`CREATE TABLE shows (`
    `show_id SERIAL PRIMARY KEY,`
    `show_time TIMESTAMP NOT NULL, -- Data i czas`
    `price DECIMAL(5, 2) NOT NULL,`
    `movie_id INT NOT NULL,`
    `screen_id INT NOT NULL,`
    `FOREIGN KEY (movie_id) REFERENCES movies(movie_id),`
    `FOREIGN KEY (screen_id) REFERENCES screens(screen_id)`
`);`


Modyfikacja klas Java (modeli): W klasach takich jak Movie, User, Booking, Show itd., będziesz musiał usunąć statyczny licznik id (np. static private int id = 0;), ponieważ identyfikatory będą generowane przez bazę danych (np. SERIAL w PostgreSQL).

Utworzenie klas DAO (Data Access Object) / Repozytoriów: Dla każdej głównej encji (np. Movie, User, Booking, Show) stworzysz oddzielną klasę, która będzie odpowiedzialna za operacje CRUD (Create, Read, Update, Delete) na bazie danych.

Przykład MovieDAO.java:
Java

package src.dao; // Nowy pakiet dla DAO

import src.Movie;
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class MovieDAO {
    private Connection connection;

    public MovieDAO(Connection connection) {
        this.connection = connection;
    }

    public void addMovie(Movie movie) throws SQLException {
        String sql = "INSERT INTO movies (title, description, language, genre, duration_minutes, release_date, poster_url, audio_type) VALUES (?, ?, ?, ?, ?, ?, ?, ?)";
        try (PreparedStatement pstmt = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
            pstmt.setString(1, movie.getTitle());
            pstmt.setString(2, movie.getDescription());
            pstmt.setString(3, movie.getLanguage());
            pstmt.setString(4, movie.getGenre());
            pstmt.setInt(5, movie.getDurationMinutes());
            pstmt.setDate(6, new java.sql.Date(movie.getReleaseDate().getTime())); // Konwersja java.util.Date na java.sql.Date
            pstmt.setString(7, movie.getPosterUrl());
            pstmt.setString(8, movie.getAudioType().name()); // Zapisujemy enum jako String
            pstmt.executeUpdate();

            try (ResultSet generatedKeys = pstmt.getGeneratedKeys()) {
                if (generatedKeys.next()) {
                    // Ustaw ID wygenerowane przez bazę danych w obiekcie Movie
                    movie.setMovieId(generatedKeys.getInt(1));
                }
            }
        }
    }

    public Movie getMovieById(int id) throws SQLException {
        String sql = "SELECT * FROM movies WHERE movie_id = ?";
        try (PreparedStatement pstmt = connection.prepareStatement(sql)) {
            pstmt.setInt(1, id);
            try (ResultSet rs = pstmt.executeQuery()) {
                if (rs.next()) {
                    // Tworzenie obiektu Movie z ResultSet
                    return new Movie(
                        rs.getString("title"),
                        rs.getString("description"),
                        rs.getString("language"),
                        rs.getString("genre"),
                        rs.getInt("duration_minutes"),
                        rs.getDate("release_date"),
                        rs.getString("poster_url"),
                        Movie.AudioType.valueOf(rs.getString("audio_type"))
                    );
                }
            }
        }
        return null;
    }

    // Podobnie metody updateMovie, deleteMovie, getAllMovies
}