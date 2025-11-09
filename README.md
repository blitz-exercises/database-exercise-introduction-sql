# SQL Introduction Exercises - Spring Boot Project

A Spring Boot application for learning SQL fundamentals with an H2 in-memory database accessible via the H2 Console web interface.

## 📋 Prerequisites

Before you begin, make sure you have the following installed:

1. **Java Development Kit (JDK) 17 or higher**
   - Check if installed: `java -version` in terminal
   - If not installed, download from: https://adoptium.net/ or https://www.oracle.com/java/technologies/downloads/

2. **Maven 3.6+** (for terminal/command line usage)
   - Check if installed: `mvn -version` in terminal
   - If not installed, download from: https://maven.apache.org/download.cgi
   - Or install via Homebrew (macOS): `brew install maven`

3. **IntelliJ IDEA** (optional, but recommended)
   - Community Edition is free: https://www.jetbrains.com/idea/download/

---

## 🚀 Quick Start Guide

### Option 1: Running with IntelliJ IDEA (Recommended for Beginners)

#### Step 1: Open the Project in IntelliJ

1. **Launch IntelliJ IDEA**

2. **Open the Project:**
   - Click `File` → `Open...` (or `Open` on welcome screen)
   - Navigate to the project folder: `database-exercise-introduction-sql`
   - Select the folder and click `Open`
   - IntelliJ will detect it's a Maven project automatically

3. **Wait for Maven Import:**
   - IntelliJ will show a notification: "Maven projects need to be imported"
   - Click `Import Maven Project` or `Enable Auto-Import`
   - Wait for dependencies to download (progress bar at bottom)
   - This may take 1-3 minutes on first run

#### Step 2: Verify Project Setup

1. **Check Project Structure:**
   - In the Project panel (left side), you should see:
     - `src/main/java/com/blitz/introductionsql/DatabaseIntroductionSqlApplication.java`
     - `src/main/resources/application.yaml`
     - `pom.xml` (Maven configuration)

2. **Verify Java SDK:**
   - Right-click on `pom.xml` → `Maven` → `Reload Project`
   - Go to `File` → `Project Structure` (or `⌘;` on Mac / `Ctrl+Alt+Shift+S` on Windows)
   - Under `Project`, ensure `SDK` is set to Java 17 or higher
   - If not, click dropdown → `Add SDK` → `Download JDK` → Select version 17

#### Step 3: Run the Application

**Method A: Using the Run Button (Easiest)**

1. **Locate the Main Class:**
   - Open `src/main/java/com/blitz/introductionsql/DatabaseIntroductionSqlApplication.java`
   - You'll see a green play icon (▶) next to the `main` method or class name

2. **Run the Application:**
   - Click the green play icon (▶) next to `DatabaseIntroductionSqlApplication`
   - Or right-click on the class → `Run 'DatabaseIntroductionSqlApplication'`
   - Or use shortcut: `Shift+F10` (Windows/Linux) or `Ctrl+R` (Mac)

3. **Check Console Output:**
   - At the bottom, you'll see the "Run" tab
   - Look for: `Started DatabaseIntroductionSqlApplication in X.XXX seconds`
   - If you see errors, scroll up to read them

**Method B: Using Run Configuration**

1. **Create Run Configuration:**
   - Click `Run` → `Edit Configurations...`
   - Click `+` → `Application`
   - Set:
     - **Name:** `Database Introduction SQL App`
     - **Main class:** `com.blitz.introductionsql.DatabaseIntroductionSqlApplication`
     - **Use classpath of module:** `database-exercise-introduction-sql`
   - Click `OK`

2. **Run:**
   - Select the configuration from dropdown (top right)
   - Click green play button (▶)

#### Step 4: Access H2 Console

1. **Open Browser:**
   - Once the app is running, open your web browser
   - Go to: **http://localhost:8080/h2-console**

2. **Login to H2 Console:**
   - **JDBC URL:** `jdbc:h2:mem:introductionsqldb`
   - **User Name:** `sa`
   - **Password:** (leave empty)
   - Click `Connect`

3. **You're In!**
   - You should now see the H2 Console SQL editor
   - You can run SQL queries here
   - Try: `SELECT 1;` to test

#### Step 5: Stop the Application

- In IntelliJ, click the red square (■) button in the Run toolbar
- Or press `Ctrl+F2` (Windows/Linux) or `⌘+F2` (Mac)

---

### Option 2: Running from Terminal/Command Line

#### Step 1: Open Terminal

- **macOS/Linux:** Open Terminal app
- **Windows:** Open Command Prompt or PowerShell

#### Step 2: Navigate to Project Directory

```bash
cd /path/to/database-exercise-introduction-sql
```

**Example on macOS:**
```bash
cd ~/FunProjects/blitz/blitz-exercise-repos/oop-exercises/database-exercise-introduction-sql
```

**Example on Windows:**
```bash
cd C:\Users\YourName\path\to\database-exercise-introduction-sql
```

#### Step 3: Verify Java and Maven

Check Java version:
```bash
java -version
```
Should show: `openjdk version "17"` or higher

Check Maven version:
```bash
mvn -version
```
Should show: `Apache Maven 3.6.x` or higher

#### Step 4: Build the Project (First Time Only)

```bash
mvn clean install
```

This will:
- Download all dependencies (may take 2-5 minutes first time)
- Compile the code
- Run tests (if any)

**Expected output:** `BUILD SUCCESS` at the end

#### Step 5: Run the Application

**Method A: Using Maven Spring Boot Plugin (Recommended)**

```bash
mvn spring-boot:run
```

**Method B: Using Java Directly**

First, build a JAR:
```bash
mvn clean package
```

Then run:
```bash
java -jar target/database-exercise-introduction-sql-1.0.0.jar
```

#### Step 6: Verify Application Started

Look for this in the terminal output:
```
Started DatabaseIntroductionSqlApplication in X.XXX seconds
```

**Common Issues:**
- **Port 8080 already in use:** Change port in `application.yaml` or stop other application using port 8080
- **Java version error:** Make sure you have JDK 17+
- **Maven not found:** Install Maven or add it to PATH

#### Step 7: Access H2 Console

1. **Open Browser:**
   - Go to: **http://localhost:8080/h2-console**

2. **Login:**
   - **JDBC URL:** `jdbc:h2:mem:introductionsqldb`
   - **User Name:** `sa`
   - **Password:** (leave empty)
   - Click `Connect`

#### Step 8: Stop the Application

- In terminal, press `Ctrl+C` (Windows/Linux/Mac)
- Press `Ctrl+C` again if it doesn't stop immediately

---

## 📚 Using the Exercises

Once you have the H2 Console open, you can work through the SQL exercises:

### Exercise Files Location:

- **Exercise 1:** `exercises/01-basic-operations/README.md` (Super Easy)
- **Exercise 2:** `exercises/02-filtering-sorting/README.md` (Easy)
- **Exercise 3:** `exercises/03-aggregation-functions/README.md` (Easy-Medium)
- **Exercise 4:** `exercises/04-advanced-filtering/README.md` (Medium)
- **Exercise 5:** `exercises/05-subqueries/README.md` (Medium-Advanced)
- **Exercise 6:** `exercises/06-update-delete/README.md` (Easy-Medium - UPDATE and DELETE)
- **Exercise 7:** `exercises/07-table-management/README.md` (Medium - Table Management)
- **Exercise 8:** `exercises/08-advanced-features/README.md` (Medium - Advanced Features)

### Quick Test Query

Try this in the H2 Console to verify everything works:

```sql
CREATE TABLE test_table (
    id INT PRIMARY KEY,
    name VARCHAR(50)
);

INSERT INTO test_table VALUES (1, 'Hello H2!');

SELECT * FROM test_table;

DROP TABLE test_table;
```

---

## 🔧 Troubleshooting

### Problem: "Port 8080 is already in use"

**Solution:**
1. Find what's using port 8080:
   - **macOS/Linux:** `lsof -i :8080` or `netstat -an | grep 8080`
   - **Windows:** `netstat -ano | findstr :8080`
2. Stop that application or change port in `application.yaml`:
   ```yaml
   server:
     port: 8081  # Change to any available port
   ```
3. Access H2 Console at: `http://localhost:8081/h2-console`

### Problem: "Cannot resolve symbol" errors in IntelliJ

**Solution:**
1. Right-click on `pom.xml` → `Maven` → `Reload Project`
2. Go to `File` → `Invalidate Caches...` → `Invalidate and Restart`
3. Wait for IntelliJ to re-index

### Problem: Maven dependencies not downloading

**Solution:**
1. Check internet connection
2. Try: `mvn clean install -U` (forces update)
3. Check Maven settings: `~/.m2/settings.xml` (should exist or be created automatically)

### Problem: H2 Console shows "Database not found"

**Solution:**
1. Make sure JDBC URL is exactly: `jdbc:h2:mem:introductionsqldb`
2. Check that application is running (look for "Started" message)
3. Try refreshing the browser page

### Problem: Application won't start - "ClassNotFoundException"

**Solution:**
1. Clean and rebuild: `mvn clean install`
2. In IntelliJ: `Build` → `Rebuild Project`
3. Make sure `pom.xml` is valid XML (check for syntax errors)

### Problem: Java version mismatch

**Solution:**
1. Check Java version: `java -version`
2. If not Java 17+, install JDK 17
3. In IntelliJ: `File` → `Project Structure` → Set SDK to Java 17

---

## 📁 Project Structure

```
database-exercise-introduction-sql/
├── pom.xml                                    # Maven configuration
├── README.md                                  # This file
├── .gitignore                                 # Git ignore rules
├── exercises/                                 # Exercise materials
│   ├── 01-basic-operations/
│   │   └── README.md
│   ├── 02-filtering-sorting/
│   │   └── README.md
│   ├── 03-aggregation-functions/
│   │   └── README.md
│   ├── 04-advanced-filtering/
│   │   └── README.md
│   ├── 05-subqueries/
│   │   └── README.md
│   ├── 06-update-delete/
│   │   └── README.md
│   ├── 07-table-management/
│   │   └── README.md
│   └── 08-advanced-features/
│       └── README.md
└── src/
    └── main/
        ├── java/
        │   └── com/
        │       └── blitz/
        │           └── introductionsql/
        │               └── DatabaseIntroductionSqlApplication.java
        └── resources/
            └── application.yaml                # Spring Boot configuration
```

---

## 🎯 Next Steps

1. **Start with Exercise 1:**
   - Read `exercises/01-basic-operations/README.md`
   - Open H2 Console and follow the exercise steps

2. **Progress through exercises:**
   - Complete exercises in order (1 → 2 → 3 → 4 → 5 → 6 → 7 → 8)
   - Each exercise builds on previous concepts

---

## 💡 Tips

- **H2 Console Tips:**
  - Use `Ctrl+Enter` to run SQL queries
  - Results appear below the SQL editor
  - You can save queries for later reference

- **IntelliJ Tips:**
  - Use `Ctrl+Space` for code completion
  - Use `Ctrl+Click` to navigate to class definitions
  - Use `Alt+Enter` for quick fixes

- **Maven Tips:**
  - `mvn clean` - removes compiled files
  - `mvn compile` - compiles source code
  - `mvn test` - runs tests
  - `mvn package` - creates JAR file

---

## 📞 Need Help?

If you're stuck:
1. Check the Troubleshooting section above
2. Verify all prerequisites are installed
3. Make sure you're following the steps in order
4. Check the console/terminal output for error messages

---

## 🎓 Learning Resources

- **Spring Boot Documentation:** https://spring.io/projects/spring-boot
- **H2 Database Documentation:** https://www.h2database.com/html/main.html
- **SQL Tutorial:** https://www.w3schools.com/sql/

---

**Happy Learning! 🚀**

