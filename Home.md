# Thai Flashcards – Web Project

An interactive Thai consonant learning app that runs on `localhost` with:

- Java + Spark server
- HTML/CSS/JavaScript/Java frontend
- Login page (demo user: `alice` / `secret`)
- Flashcard interface that shows random Thai consonants from the backend

---

## 1. Project Overview

This project is a small web application for practicing Thai consonants using flashcards.

The app has three main pages:

1. **Home (`index.html`)** – introduction and “Get Started” button  
2. **Login (`login.html`)** – user login (demo account)  
3. **Training (`welcome.html`)** – flashcard interface with random Thai consonants

The backend is written in Java using the **Spark** micro-framework and serves both:

- static HTML files, and  
- simple JSON APIs for login and flashcards.

---

## 2. Tech Stack

**Backend**

- Java (JDK 17+ recommended)
- Spark Java (embedded web server)
- Maven (using `mvnw` / `mvnw.cmd` wrapper)
- Gson (JSON serialization)

**Frontend**

- HTML5
- CSS3 (custom styles, no hea

