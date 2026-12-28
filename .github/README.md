🌐 **Language:**

English | [Bahasa Indonesia](README-ID.md)

# Memory Matching Card Game - Java Swing Desktop Game with MySQL

**Memory Matching Card Game** is a Java Swing desktop application built with Apache NetBeans and MySQL (JDBC) that combines classic pair-matching gameplay across three difficulty grids with SHA-256 user authentication, a filterable Top 10 leaderboard, custom PNG card artwork, and a role-based admin dashboard.

---

## Table of Contents

- [Overview & Key Features](#overview--key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started (Local)](#getting-started-local)
- [Database Configuration](#database-configuration)
- [Database Setup](#database-setup)
- [Customizing Card Assets](#customizing-card-assets)
- [Security Notes](#security-notes)

---

## Overview & Key Features

- **User Authentication & Role-Based Routing:** Supports user registration and login (`LoginForm`) backed by MySQL with SHA-256 password hashing (`PasswordUtil`). Newly registered accounts default to the `user` role (minimum 4-character password, duplicate-username check), while `admin` accounts are routed directly to `AdminDashboard`.
- **In-Memory Session Management:** Tracks the active authenticated user via a thread-safe singleton (`SessionManager`) and clears session state on logout or application exit.
- **Three Difficulty Grids:** Players choose a difficulty level from `MainMenu` before starting a match:
  - **Easy:** `4x4` grid (16 cards / 8 pairs)
  - **Medium:** `4x6` grid (24 cards / 12 pairs)
  - **Hard:** `6x6` grid (36 cards / 18 pairs)
- **Timed Memory Gameplay & Scoring:** Starts each round with a **3-second face-up preview** (`3000 ms`) before flipping cards face-down and starting an elapsed timer (`MM:SS`). Each matched pair awards **+100 points**, mismatched pairs remain visible for **800 ms** before flipping back, and winning automatically persists the score, duration, and difficulty to `play_history`.
- **Responsive Square Card Layout:** Uses a custom `SquareCardGridLayout` to center the board and scale square card buttons dynamically when the window resizes.
- **Custom PNG Cards with Auto-Fallback:** Loads front and back PNG artwork from `assets/cards/front/` and `assets/cards/back/card_back.png`. Automatically generates 18 sample numbered PNGs and a `?` back image if folders are empty, and falls back to letter symbols (`A`–`R`) and `❓` if images are unavailable.
- **Top 10 Leaderboard:** Displays the top 10 recorded matches (`LeaderboardForm`) filtered by `All`, `Easy`, `Medium`, or `Hard`, sorted by highest score, fastest completion duration, and most recent play timestamp.
- **Admin Dashboard:** Provides full user management (`CREATE`, `UPDATE`, `DELETE` with `admin`/`user` role assignment) and full play history oversight with record deletion (`AdminDashboard`).

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Language & Runtime | Java SE 8 (`javac.source=1.8`, `javac.target=1.8`, UTF-8) |
| Desktop UI | Java Swing (`javax.swing.*`), Nimbus Look & Feel, NetBeans GUI Builder (`.form`) |
| Database | MySQL / MariaDB (`InnoDB`, `utf8mb4_general_ci`) |
| Database Driver | MySQL Connector/J `9.6.0` (`com.mysql.cj.jdbc.Driver`) |
| Build & IDE | Apache Ant (`build.xml`), Apache NetBeans (`nbproject/`) |
| Password Hashing | Java `MessageDigest` (`SHA-256`, UTF-8 hex encoding) |

---

## Project Structure

```text
memory-matching-card-game-main/
├── assets/
│   └── cards/
│       ├── back/
│       │   └── card_back.png                       # Card back PNG artwork
│       └── front/
│           └── card_01.png ... card_08.png         # Card front PNG artwork (8 bundled designs)
├── dist/
│   ├── lib/
│   │   └── mysql-connector-j-9.6.0.jar             # Bundled MySQL JDBC driver
│   ├── memory-matching-card-game.jar               # Pre-built executable JAR
│   └── README.TXT                                  # Auto-generated NetBeans build output note
├── nbproject/
│   ├── build-impl.xml                              # NetBeans Ant build implementation
│   ├── project.properties                          # Project metadata, Java 8 target, classpath config
│   └── project.xml                                 # NetBeans project definition
├── sql/
│   └── memorycard_game.sql                         # MySQL schema dump (users & play_history tables)
├── src/
│   └── memorymatchingcardgame/
│       ├── AdminDashboard.java (.form)             # Admin UI for user CRUD and play history deletion
│       ├── ConnectionHelper.java                   # Singleton MySQL JDBC connection helper
│       ├── GameForm.java (.form)                   # Core card-matching gameplay, timer, and scoring
│       ├── LeaderboardForm.java (.form)            # Top 10 leaderboard with difficulty filter
│       ├── LoginForm.java (.form)                  # Main entrypoint: login & registration window
│       ├── MainMenu.java (.form)                   # Player hub: difficulty picker, leaderboard, logout
│       ├── dao/
│       │   ├── PlayHistoryDAO.java                 # SQL operations for scores, Top 10, and history
│       │   └── UserDAO.java                        # SQL operations for auth and user CRUD
│       ├── model/
│       │   ├── LeaderboardEntry.java               # Ranked leaderboard row model
│       │   ├── PlayHistory.java                    # Play history entity model
│       │   ├── SessionManager.java                 # Singleton in-memory session store
│       │   └── User.java                           # User entity model
│       └── util/
│           ├── CardImageConfig.java                # PNG loader, scaler, and sample generator
│           └── PasswordUtil.java                   # SHA-256 hashing and verification utility
├── build.xml                                       # Apache Ant build entry script
├── manifest.mf                                     # JAR manifest template
├── README.md                                       # English documentation
└── README-ID.md                                    # Indonesian documentation
```

---

## Prerequisites

- **Java Development Kit (JDK) 8 or higher** (project compiles targeting Java `1.8`).
- **MySQL 8+ or MariaDB 10.4+** (e.g., via XAMPP, Laragon, or a standalone MySQL server) running locally on port `3306`.
- **Apache NetBeans** *(Optional — recommended for editing `.form` GUI layouts and building with Ant)*.
- **phpMyAdmin or `mysql` CLI** *(Optional — for importing `sql/memorycard_game.sql`)*.

---

## Getting Started (Local)

1. **Start MySQL and import the database schema** by following the [Database Setup](#database-setup) steps below.
2. **Verify database credentials** in `src/memorymatchingcardgame/ConnectionHelper.java` if your local MySQL server uses a non-default host, port, username, or password (defaults: `localhost:3306`, database `memorycard_game`, user `root`, empty password).
3. **Run the pre-built JAR from the repository root** so relative paths to `assets/cards/` resolve properly:

   ```bash
   # macOS / Linux (Bash)
   java -jar dist/memory-matching-card-game.jar

   # Windows (PowerShell)
   java -jar .\dist\memory-matching-card-game.jar
   ```

   > **Important:** Run the JAR from the **project root directory**, not from inside `dist/`. Running inside `dist/` causes `CardImageConfig` to miss the root `assets/cards/` folder and generate numbered placeholder PNGs inside `dist/assets/cards/` instead.

4. **Build and run in Apache NetBeans *(Optional — required after editing Java files)*:**
   - Open the project folder in NetBeans (`File -> Open Project`).
   - Fix the bundled JDBC library reference: right-click the project -> **Properties -> Libraries -> Classpath**, remove the stale author-local `mysql-connector-j-9.6.0.jar` reference, and add `dist/lib/mysql-connector-j-9.6.0.jar` from this repository.
   - Click **Clean and Build**, then **Run** (main class: `memorymatchingcardgame.LoginForm`).

5. **Compile and run manually from the CLI *(Optional)*:**

   ```bash
   # macOS / Linux (Bash)
   javac -encoding UTF-8 -cp "dist/lib/mysql-connector-j-9.6.0.jar" -d build/classes $(find src -name "*.java")
   java -cp "build/classes:dist/lib/mysql-connector-j-9.6.0.jar" memorymatchingcardgame.LoginForm

   # Windows (PowerShell)
   $files = Get-ChildItem -Path src -Recurse -Filter *.java | ForEach-Object { $_.FullName }
   javac -encoding UTF-8 -cp "dist\lib\mysql-connector-j-9.6.0.jar" -d build\classes $files
   java -cp "build\classes;dist\lib\mysql-connector-j-9.6.0.jar" memorymatchingcardgame.LoginForm
   ```

6. **Sign in or register:** Launch opens `LoginForm`. Register a new player account (minimum 4-character password) to access `MainMenu`, or sign in with an `admin` account to open `AdminDashboard`.

---

## Database Configuration

This project does not load a `.env` file or system environment variables. All database connection parameters are defined as static constants in `src/memorymatchingcardgame/ConnectionHelper.java`:

| Constant | Required | Description |
| :--- | :---: | :--- |
| `HOST` | Yes | MySQL server hostname (default: `localhost`). |
| `PORT` | Yes | MySQL server port (default: `3306`). |
| `DATABASE` | Yes | Target schema name (default: `memorycard_game`). |
| `USER` | Yes | MySQL username (default: `root`). |
| `PASSWORD` | No | MySQL password (default: `""` empty string for local XAMPP/MariaDB setups). |
| `JDBC_URL` | Yes | Built automatically with `?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Jakarta`. |

After modifying any constant in `ConnectionHelper.java`, recompile the project before running.

---

## Database Setup

The dump file `sql/memorycard_game.sql` defines two InnoDB tables (`users` and `play_history` with a cascading foreign key `fk_play_history_user`), leaderboard indexes, and one pre-seeded `admin` account. Because the SQL dump does **not** include a `CREATE DATABASE` statement, create the database first:

### Option A: Using `mysql` CLI

```bash
# macOS / Linux (Bash)
mysql -u root -e "CREATE DATABASE IF NOT EXISTS memorycard_game CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
mysql -u root memorycard_game < sql/memorycard_game.sql

# Windows (PowerShell)
mysql -u root -e "CREATE DATABASE IF NOT EXISTS memorycard_game CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
Get-Content .\sql\memorycard_game.sql | mysql -u root memorycard_game
```

### Option B: Using phpMyAdmin

1. Open phpMyAdmin and create a new database named `memorycard_game` (`utf8mb4_general_ci`).
2. Select `memorycard_game`, open the **Import** tab, choose `sql/memorycard_game.sql`, and click **Import**.

### Database Schema Summary

- **`users`:** `id` (PK, `AUTO_INCREMENT`), `username` (`VARCHAR(100)`), `password` (`VARCHAR(100)`, SHA-256 hex), `role` (`VARCHAR(10)`, `admin` or `user`).
- **`play_history`:** `id` (PK, `AUTO_INCREMENT`), `user_id` (FK -> `users.id`, `ON DELETE CASCADE`), `score` (`INT`), `duration_seconds` (`INT`), `difficulty` (`ENUM('Easy','Medium','Hard')`), `played_at` (`TIMESTAMP`).

---

## Customizing Card Assets

Card images are managed by `CardImageConfig` using paths relative to the working directory:

- **Front images:** Place `.png` files inside `assets/cards/front/`. Files are sorted alphabetically by filename.
- **Back image:** Replace `assets/cards/back/card_back.png` with any `.png` image.
- **Deck sizing note:** The repository bundles 8 front designs (`card_01.png`–`card_08.png`), covering all 8 unique pairs in **Easy** (`4x4`). For **Medium** (12 pairs) and **Hard** (18 pairs), `CardImageConfig` cycles through available PNGs unless you add up to 18 unique `.png` files in `assets/cards/front/`.

---

## Security Notes

- **Externalize hardcoded database credentials:** `ConnectionHelper.java` embeds `USER`, `PASSWORD`, and `useSSL=false` directly in source code for local development. Move credentials to environment variables or an untracked configuration file and enable TLS/SSL before using a remote or shared database.
- **Upgrade password hashing for production:** `PasswordUtil.java` uses unsalted `SHA-256`, which is vulnerable to offline brute-force and rainbow-table attacks. Replace it with a salted adaptive algorithm (`bcrypt`, `PBKDF2`, or `Argon2`) for production deployments.
- **Replace the seeded admin password:** `sql/memorycard_game.sql` includes a pre-seeded `admin` account for local testing. Update its password immediately after importing the database.
- **Avoid double-hashing on Admin user updates:** Clicking a row in `AdminDashboard` populates the password field with the stored SHA-256 hash, and clicking `UPDATE` hashes the field value again via `PasswordUtil.hash()`. Always enter a fresh plaintext password when updating a user, or modify `UserDAO.updateUser()` to skip re-hashing when the password is unchanged.
- **Enforce unique usernames in SQL:** Duplicate username checks are enforced in `LoginForm` but not in `AdminDashboard` or at the schema level. Add a `UNIQUE` constraint on `users.username` if deploying beyond local coursework.
- **Keep local build and IDE files untracked:** Add a `.gitignore` covering `build/`, `dist/`, and `nbproject/private/` so machine-specific paths and compiled artifacts are not committed.