# 🎯 Smart Quiz + Gaming App

A fully-featured JavaFX + MySQL desktop application with a quiz module, click-game, leaderboard, and admin panel.

---

## ✨ Features

| Module | What it Does |
|---|---|
| **Auth** | Register/Login with MySQL-backed validation |
| **Quiz** | 15-second timer MCQs, live feedback, score tracking |
| **Click Game** | Tap as fast as possible in 10 seconds |
| **Leaderboard** | Top 10 players ranked by best total score |
| **Admin Panel** | Add / Edit / Delete questions • View all users |

---

## 🛠️ Prerequisites

| Tool | Version |
|---|---|
| Java JDK | 17 or higher |
| Maven | 3.8+ |
| MySQL | 8.0+ |
| MySQL Connector/J | bundled via Maven |

---

## 🗄️ Step 1 — Set Up the Database

1. Open **MySQL Workbench** or run MySQL CLI:
   ```bash
   mysql -u root -p
   ```

2. Run the SQL setup script:
   ```sql
   source /path/to/SmartQuizApp/database/smart_quiz.sql;
   ```
   Or from terminal:
   ```bash
   mysql -u root -p < database/smart_quiz.sql
   ```

3. This creates:
   - Database: `smart_quiz_db`
   - Tables: `users`, `questions`, `scores`
   - Admin account: `admin` / `admin123`
   - Test user: `player1` / `1234`
   - 15 sample questions

---

## ⚙️ Step 2 — Configure DB Credentials

Open `src/main/java/com/smartquiz/db/DBConnection.java` and update:

```java
private static final String URL      = "jdbc:mysql://localhost:3306/smart_quiz_db";
private static final String USER     = "root";       // ← your MySQL username
private static final String PASSWORD = "root";       // ← your MySQL password
```

---

## 🚀 Step 3 — Build and Run

```bash
cd SmartQuizApp

# Build the project
mvn compile

# Run the JavaFX application
mvn javafx:run
```

---

## 🔑 Default Credentials

| Account | Username | Password | Access |
|---|---|---|---|
| Admin | `admin` | `admin123` | Full admin panel |
| Player | `player1` | `1234` | Regular dashboard |
| New user | Register on screen | — | Create your own |

---

## 📁 Project Structure

```
SmartQuizApp/
├── src/main/java/com/smartquiz/
│   ├── Main.java                   # JavaFX app entry point
│   ├── db/DBConnection.java        # MySQL JDBC singleton
│   ├── model/                      # User, Question, Score POJOs
│   ├── dao/                        # UserDAO, QuestionDAO, ScoreDAO
│   ├── controller/                 # All screen controllers
│   └── util/SessionManager.java   # Logged-in user session
├── src/main/resources/com/smartquiz/
│   ├── *.fxml                      # Screen layouts
│   └── styles.css                  # Global dark theme
├── database/smart_quiz.sql         # DB setup script
└── pom.xml                         # Maven build config
```

---

## 🎮 How to Play

1. **Register** a new account or log in with `player1` / `1234`
2. **Dashboard** → choose Quiz or Game
3. **Quiz**: Answer MCQs within 15 s each — correct answers shown after each question
4. **Click Game**: Click the button as many times as possible in 10 seconds
5. **Leaderboard**: Check where you rank against other players
6. Scores are saved automatically to the database after each session

---

## 🔧 Admin Panel

Login with `admin` / `admin123` to access:
- **Questions tab**: Add, edit, or delete MCQ questions
- **Users tab**: View all registered players and their scores

---

## 📌 OOP Concepts Used

| Concept | Where |
|---|---|
| Encapsulation | All model classes (getters/setters) |
| Singleton | `DBConnection`, `SessionManager` |
| Inheritance | `implements Initializable` in controllers |
| Abstraction | DAO layer hides SQL from controllers |
| Separation of Concerns | Model → DAO → Controller → FXML |

---

## 🐛 Troubleshooting

| Problem | Fix |
|---|---|
| `Communications link failure` | Check MySQL is running; verify URL/port in DBConnection |
| `No suitable driver` | Ensure MySQL dependency is in pom.xml (already included) |
| `JavaFX not found` | Run with `mvn javafx:run` not just `java -jar` |
| Questions not showing | Log in as admin and add questions first |
