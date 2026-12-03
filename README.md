# Online GameShop (`Game Range`) — Architectural Report

## 1. Executive Summary

**Online GameShop** is a desktop e-commerce and digital storefront application built with **Java 21**, **JavaFX 21 (FXML)**, and **MySQL** (`mysql-connector-j` 9.0.0). It provides dual-role workflows—an **Admin Portal** for catalog management, customer moderation, and sales analytics, and a **Customer Portal** for browsing games, managing a shopping cart, purchasing titles, and viewing a personal library.

All screens run at a fixed `1280 × 720` resolution inside a single JavaFX `Stage`, backed by a local MySQL database (`gamerange`) accessed via JDBC.

---

## 2. Technology Stack & Build Configuration

| Component | Version / Detail | Source |
| :--- | :--- | :--- |
| **Language & Runtime** | Java `21` (`maven-compiler-plugin` `3.13.0`, JPMS `module com.example.demo`) | [pom.xml](pom.xml), [module-info.java](src/main/java/module-info.java) |
| **UI Framework** | JavaFX `21` (`javafx-controls`, `javafx-fxml`, `javafx-maven-plugin` `0.0.8`) | [pom.xml](pom.xml) |
| **Database Driver** | MySQL Connector/J `9.0.0` (`java.sql`, `mysql.connector.j`) | [pom.xml](pom.xml), [module-info.java](src/main/java/module-info.java) |
| **Test Dependency** | JUnit Jupiter `5.10.2` (`test` scope; no `src/test` suite present) | [pom.xml](pom.xml) |
| **Entry Point** | `com.example.demo.HelloApplication` (`welcome.fxml`) | [HelloApplication.java](src/main/java/com/example/demo/HelloApplication.java), [MANIFEST.MF](src/main/resources/META-INF/MANIFEST.MF) |

---

## 3. High-Level Architecture

### Architectural Style
- **Scene-Controller MVC (JavaFX + FXML)**: Each screen pairs an `.fxml` declarative layout (`14` full scenes + `1` reusable card partial `usercontroller/games.fxml`) with a Java controller class.
- **Centralized Scene Router**: `HelloApplication.changeScene(String fxml)` loads `<fxml>.fxml` via `FXMLLoader` and swaps the `Scene` on a static `Stage` (`1280 × 720`).
- **Database-Centric State & Hybrid Data Access**:
  - **Singleton JDBC Connection**: `ConnectionSingleton` eagerly opens one static `java.sql.Connection` to `jdbc:mysql://localhost:3306/gamerange` (`AdminLoginController` is the sole exception, calling `DriverManager.getConnection(...)` directly).
  - **Partial Service Layer**: `GameService` encapsulates `INSERT`, `DELETE`, and `UPDATE` operations on `gamelist` for `AdminAddGames` and `AdminRemoveGames`.
  - **Controller-Direct JDBC**: All remaining controllers embed SQL queries and `ResultSet` mapping directly inside event handlers and `Initializable.initialize(...)` methods.
- **Database-Backed Session Tracking**: Instead of an in-memory session holder, `UserLoginController` writes the logged-in username to a `currentuser` table; user-portal controllers query `currentuser` on scene load and delete from it on logout.

### System Architecture Diagram

```mermaid
flowchart TB
    subgraph View["Presentation Layer (JavaFX FXML - 1280x720)"]
        Welcome["welcome.fxml"]
        AuthViews["adminlogin.fxml / userlogin.fxml / registration.fxml"]
        AdminViews["admindashboard / adminaddgames / adminremovegames / customerinfo / adminstats"]
        UserViews["userdashboard / buygames (+ games.fxml) / usercart / userlibrary / useraccountinfo"]
    end

    subgraph App["Application & Navigation"]
        Main["HelloApplication (Static Stage + changeScene)"]
    end

    subgraph Controllers["Controller Layer"]
        OtherCtrl["othercontroller\n(WelcomeController, RegistrationController)"]
        AdminCtrl["admincontroller\n(AdminLogin, AdminDashboard, AdminAddGames,\nAdminRemoveGames, CustomerInfo, AdminStats)"]
        UserCtrl["usercontroller\n(UserLogin, UserDashboard, BuyGames, GamesController,\nUserCart, UserLibrary, UserAccountInfo)"]
    end

    subgraph Services["Service & Model Layer"]
        GameSvc["GameService"]
        Models["adminModel (AddGame, Product, Customer)\nuserModel (Library) | model (RecentActivity)\nusercontroller (Games)"]
    end

    subgraph Data["Data Access & Persistence"]
        Conn["ConnectionSingleton (JDBC)"]
        DB[("MySQL: gamerange\n(localhost:3306)")]
    end

    View <--> Controllers
    Controllers --> Main
    AdminCtrl --> GameSvc
    Controllers --> Models
    GameSvc --> Conn
    Controllers --> Conn
    AdminCtrl -.->|"AdminLoginController\ndirect DriverManager"| DB
    Conn --> DB
```

---

## 4. Package & Component Breakdown

### 4.1 Core & Infrastructure
| Package | Class | Responsibility |
| :--- | :--- | :--- |
| `com.example.demo` | `HelloApplication` | Launches JavaFX `Stage`, loads `welcome.fxml`, provides static `changeScene(String)`. |
| `com.example.demo.utility` | `ConnectionSingleton` | Holds eager static JDBC `Connection` (`localhost:3306/gamerange`, `root` / `1210`). |
| `com.example.demo.service` | `GameService` | Executes parameterized `INSERT`, `DELETE`, and `UPDATE` operations against `gamelist`. |

### 4.2 Entry & Registration (`com.example.demo.othercontroller`)
| Controller | FXML | Responsibility |
| :--- | :--- | :--- |
| `WelcomeController` | `welcome.fxml` | Routes user to Admin Login (`adminlogin`) or Customer Login (`userlogin`). |
| `RegistrationController` | `registration.fxml` | Validates signup fields, checks `userinfo` for duplicate `username`/`email`, and inserts new customer records. |

### 4.3 Admin Portal (`com.example.demo.admincontroller`)
| Controller | FXML | Responsibility |
| :--- | :--- | :--- |
| `AdminLoginController` | `adminlogin.fxml` | Authenticates against `admininfo` and navigates to `admindashboard`. |
| `AdminDashboard` | `admindashboard.fxml` | Displays total game stock, top-earning game, last 3 added games (`RecentActivity`), and inline admin credential update (`oldAdminInfoEvent` / `saveNewAdminInfoEvent`). |
| `AdminAddGames` | `adminaddgames.fxml` | Populates spec/genre/platform dropdowns, chooses local cover images via `FileChooser`, and persists new games via `GameService.addGame()`. |
| `AdminRemoveGames` | `adminremovegames.fxml` | Displays `TableView<Product>` from `gamelist`, supports search by exact field match, previews specs/cover image, updates records (`GameService.updateGame()`), and deletes records (`GameService.removeGame()`). |
| `CustomerInfoController` | `customerinfo.fxml` | Lists customers (`TableView<Customer>`), inspects profile details and purchased library (`TableView<Library>`), and bans customers (deletes from `userinfo` and `selectedgames`). |
| `AdminStats` | `adminstats.fxml` | Aggregates total copies sold, total revenue, top-selling game, top buyer, and populates a genre `BarChart<String, Integer>` from `selectedgames`. |

### 4.4 Customer Portal (`com.example.demo.usercontroller`)
| Controller | FXML | Responsibility |
| :--- | :--- | :--- |
| `UserLoginController` | `userlogin.fxml` | Validates credentials against `userinfo`, records `username` in `currentuser`, and opens `userdashboard`. |
| `UserDashboard` | `userdashboard.fxml` | Displays copies owned, total spent, favorite genre, achievement tier (`Rookie Buyer` → `Ultimate Gamer`), and up to 3 most recent purchases. |
| `BuyGamesController` | `buygames.fxml` | Loads `gamelist` into a 5-column `GridPane` of dynamically loaded `games.fxml` cards; supports Enter-key filtering by title, genre, or platform. |
| `GamesController` | `usercontroller/games.fxml` | Card controller that renders a game's cover, title, genre, platform, price, and adds items to `currentusercartlist`. |
| `UserCartController` | `usercart.fxml` | Lists cart items with cumulative `totalPrice`, shows hardware specs on row selection, removes items, and checks out (`currentusercartlist` → `selectedgames`). |
| `UserLibraryController` | `userlibrary.fxml` | Displays owned games from `selectedgames`, filters on Enter, shows `gamelist` metadata on click, and removes games from the user's library. |
| `UserAccountInfo` | `useraccountinfo.fxml` | Loads profile from `userinfo`, verifies `oldPassword` to unlock `newPassword`, and updates profile fields. |

### 4.5 Domain Models & Data Structures
| Package | Class | Fields / Purpose |
| :--- | :--- | :--- |
| `adminModel` | `AddGame` | Full 13-field game payload (metadata + `description`, `image`, `cpu`, `windows`, `ram`, `gpu`, `storage`). |
| `adminModel` | `Product` | 7-field catalog summary (`title`, `genre`, `type`, `platform`, `releaseDate`, `price`, `imagePath`) for `TableView`. |
| `adminModel` | `Customer` | 5-field customer record (`username`, `email`, `address`, `mobile`, `gender`). |
| `userModel` | `Library` | 5-field owned game entry (`title`, `genre`, `platform`, `purchaseDate`, `image`). |
| `model` | `RecentActivity` | 5-field dashboard summary (`name`, `genre`, `date`, `price`, `image`). |
| `usercontroller` | `Games` | 6-field storefront/cart item (`name`, `genre`, `platform`, `price`, `image`, `totalPrice`). |

**In-Memory Collections Used**:
- JavaFX `ObservableList<T>` (`FXCollections.observableArrayList()`) for `TableView`, `ComboBox`, and `ChoiceBox` bindings.
- `java.util.ArrayList<T>` for dashboard activity cards and catalog search buffering.
- `XYChart.Series<String, Integer>` for the `BarChart` in `AdminStats`.

---

## 5. Navigation & Purchase Data Flow

```mermaid
flowchart LR
    W["welcome"] --> AL["adminlogin"] --> AD["admindashboard"]
    AD <--> AA["adminaddgames"]
    AD <--> AR["adminremovegames"]
    AD <--> CI["customerinfo"]
    AD <--> AS["adminstats"]

    W --> UL["userlogin"] --> RG["registration"]
    UL --> UD["userdashboard"]
    UD <--> BG["buygames\n(+ games.fxml cards)"]
    UD <--> UC["usercart"]
    UD <--> ULib["userlibrary"]
    UD <--> UAI["useraccountinfo"]
```

### Checkout Sequence (`BuyGames` → `UserCart` → `UserLibrary`)

```mermaid
sequenceDiagram
    actor User
    participant Card as GamesController
    participant Cart as UserCartController
    participant DB as MySQL (gamerange)

    User->>Card: Click Add to Cart
    Card->>DB: SELECT * FROM currentuser
    Card->>DB: SELECT * FROM currentusercartlist (duplicate check)
    Card->>DB: INSERT INTO currentusercartlist (...)
    User->>Cart: Open Cart & Click Confirm Purchase
    Cart->>DB: Compare currentusercartlist vs selectedgames
    alt Not already in library
        Cart->>DB: INSERT INTO selectedgames (...)
        Cart->>DB: DELETE FROM currentusercartlist
    else Already owned
        Cart-->>User: Show Error Alert
    end
```

---

## 6. Database Schema *(Inferred from SQL Queries)*

No `.sql` migration or schema file is present in the repository. Based on the SQL statements executed across the controllers and `GameService`, the `gamerange` database comprises six tables:

| Table | Observed Columns | Primary Readers / Writers |
| :--- | :--- | :--- |
| `admininfo` | `username`, `password` | `AdminLoginController`, `AdminDashboard` |
| `userinfo` | `username`, `email`, `password`, `adress` *(sic)*, `mobile`, `gender` | `RegistrationController`, `CustomerInfoController`, `UserLoginController`, `UserAccountInfo` |
| `currentuser` | `username` | `UserLoginController` (insert), all user controllers (read / delete on logout) |
| `gamelist` | `title`, `genre`, `type`, `platform`, `release_date` *(also read as `release_Date`)*, `price`, `description`, `image`, `cpu`, `windows`, `ram`, `gpu`, `storage` | `GameService`, `AdminDashboard`, `AdminRemoveGames`, `BuyGamesController`, `UserCartController`, `UserLibraryController` |
| `currentusercartlist` | `customer_username`, `title`, `genre`, `platform`, `purchase_date`, `price`, `image` | `GamesController`, `UserCartController` |
| `selectedgames` | `customer_username`, `title`, `genre`, `platform`, `purchase_date`, `price`, `image` | `UserCartController`, `UserLibraryController`, `UserDashboard`, `CustomerInfoController`, `AdminDashboard`, `AdminStats` |

---

## 7. Architectural Findings, Bugs & Risks

### 7.1 Security & Configuration Risks
1. **Hardcoded Database Credentials**: `ConnectionSingleton` and `AdminLoginController` embed plaintext MySQL credentials (`root` / `1210`) for `localhost:3306/gamerange`.
2. **Plaintext Passwords**: `admininfo` and `userinfo` store and compare raw passwords without hashing.
3. **SQL Injection Exposure**: Multiple controllers build SQL queries via string concatenation (e.g., `AdminDashboard`, `AdminRemoveGames`, `CustomerInfoController`, `AdminStats`, `UserDashboard`, `UserLibraryController`, `UserCartController`, `UserAccountInfo`).
4. **Shared Cart & Session Tables**:
   - `currentuser` is a single unkeyed table; abnormal termination skips logout cleanup and leaves stale usernames.
   - `GamesController` and `UserCartController` read and clear `currentusercartlist` globally (`SELECT * FROM currentusercartlist;`, `DELETE FROM currentusercartlist;`) without scoping by `customer_username`.

### 7.2 Logic & Runtime Defects
- **`AdminDashboard.initialize()`**: Calls `list.get(list.size() - 1/2/3)` unconditionally (`IndexOutOfBoundsException` when `gamelist` has `< 3` rows) and sets `priceLabel3` using `recentActivity1.getPrice()` instead of `recentActivity2.getPrice()` (line 273).
- **`AdminStats.initialize()`**: Appends a new `(genre, count++)` `XYChart.Data` point for every row in `selectedgames` instead of aggregating one series entry per genre, and performs nested full-table queries inside the `ResultSet` loop.
- **`AdminLoginController` & `AdminDashboard.oldAdminInfoEvent()`**: Trigger error alerts inside `while (resultSet.next())` for each non-matching row instead of evaluating after the loop; `AdminLoginController` also opens an unclosed `Connection`.
- **`AdminAddGames.saveGameListEvent()`**: Calls `.getValue().isEmpty()` on `ComboBox`/`ChoiceBox` (`gameGenre`, `gameType`, `gamePlatform`) before checking for `null` (line 77), causing a `NullPointerException` if left unselected.
- **`AdminRemoveGames`**:
  - `updateEvent()` passes `""` for `description`, while `GameService.updateGame()` omits `description` from its `UPDATE` statement and binds `product.getPrice()` as a `String` (`setString(18, ...)`).
  - `tableEvent()` dereferences `product` without a `null` check.
- **`RegistrationController.saveUserInfo()`**: Calls `genderRadio.getSelectedToggle().isSelected()` when `getSelectedToggle()` can be `null` (line 39).
- **`UserAccountInfo`**: `checkPasswordEvent()` constructs an error `Alert` on mismatch without calling `showAndWait()` (lines 60–64); `updateEvent()` reads `gender.getSelectedToggle()` before the `null` guard when `newPassword` is non-empty, and username updates do not cascade to `currentuser` or `selectedgames`.
- **`UserDashboard.initialize()`**: Uses hardcoded Windows paths (`file:/D:/Online%20Gameshop/src/main/resources/com/example/demo/product%20images/1.png`–`4.png`) for achievement icons (lines 191–206).
- **`UserCartController`**:
  - `confirmPurchaseEvent()` alert text states the game `"Already exists in cart!!"` when it actually conflicts with `selectedgames` (already owned).
  - `removeGameEvent()` updates `gameList` inside `while (resultSet.next())`, so removing the final item leaves the deleted row visible in the `TableView`.
- **Unclosed JDBC Resources**: `Statement`, `PreparedStatement`, and `ResultSet` objects are not closed via `try-with-resources`.

---

## 8. Prerequisites, Build & Run

1. **Prerequisites**:
   - JDK `21` and Maven (or the included `./mvnw` wrapper).
   - Running MySQL server on `localhost:3306` with schema `gamerange` and the six tables listed in Section 6 (configured in [ConnectionSingleton.java](src/main/java/com/example/demo/utility/ConnectionSingleton.java) and [AdminLoginController.java](src/main/java/com/example/demo/admincontroller/AdminLoginController.java)).

2. **Run with Maven Wrapper**:
   ```bash
   ./mvnw clean javafx:run
   ```
   *(Or `mvn clean javafx:run` if Maven is installed globally.)*
