# 🎓 KALVI – Career Guidance Platform

**A Smart Career Guidance Platform for Students After 12th Standard**

KALVI is a web-based career guidance platform developed using **Advanced Java (Servlets, JSP, JDBC) and MySQL**. It helps students, especially those in Tamil Nadu, explore higher education opportunities, discover career paths, check government examination eligibility, and generate personalized career roadmaps.

The platform provides a centralized system for students to explore courses, access educational resources, discover government exams, and plan their future careers.

---

## 🚀 Key Features

### 👨‍🎓 Student Module
- Student registration and secure login.
- Password hashing using BCrypt.
- Personalized student dashboard.
- Course recommendations based on academic background and interests.
- Search and filter courses.
- Save courses and government examinations.
- Personalized career roadmap generation.
- Printable career roadmap.
- Notifications and upcoming examination dates.
- English and Tamil language support.

### 📚 Course Management
- Browse courses after 12th standard.
- Search courses by name.
- Filter by:
  - 12th standard group.
  - Course category.
  - Duration.
  - Career field.
  - Student interests.
- Course details and saved courses.
- Pagination for course listings.

### 🏛️ Government Examination Module
- Explore government examinations.
- Check eligibility requirements.
- Filter by qualification, age, category, and department.
- View examination dates and examination centers.
- Official source links and last-updated information.
- Clearly labelled demonstration data.

### 🗺️ Career Roadmap
- Rule-based career recommendation engine.
- Personalized course and career suggestions.
- Visual career roadmap timeline.
- Save recommendations to the database.
- Print-friendly roadmap.

### 📖 Educational Resources
- Learning and career guidance resources.
- Nearby library search by district.
- Centralized educational information.

### 🔐 Admin Module
- Admin dashboard with charts and statistics.
- Manage student records.
- Add, update, and delete courses.
- Manage government examinations.
- Manage examination dates and centers.
- Manage educational resources and libraries.
- Send notifications.
- Generate reports.
- Change admin password.

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Programming Language | Java 17 |
| Backend | Java Servlets 6 |
| Frontend | JSP, HTML, CSS, JavaScript |
| Database | MySQL 8 |
| Database Connectivity | JDBC |
| Web Server | Apache Tomcat 10.1 |
| Build Tool | Apache Maven |
| UI Framework | Bootstrap 5 |
| Icons | Font Awesome |
| Charts | Chart.js |
| Template Engine | JSTL 3 |
| Password Security | jBCrypt |
| Architecture | MVC Architecture |

---

## 🏗️ System Architecture

The project follows the **Model-View-Controller (MVC)** architecture with separate service and DAO layers.

```text
           STUDENT / ADMIN
                  |
                  v
             JSP VIEWS
                  |
                  v
          SERVLET CONTROLLERS
                  |
                  v
            SERVICE LAYER
                  |
        CareerRecommendationService
                  |
                  v
               DAO LAYER
                  |
                  v
            JDBC CONNECTION
                  |
                  v
              MYSQL DB
```

### Security Components

- `EncodingFilter` – Handles request encoding.
- `AuthenticationFilter` – Protects student pages.
- `AdminAuthorizationFilter` – Restricts admin pages.
- BCrypt – Secure password hashing.
- PreparedStatement – Protects database queries against SQL injection.
- Session timeout – Automatically expires inactive sessions after 30 minutes.

JSP files are stored inside `WEB-INF/views` to prevent direct access.

---

## 📁 Project Structure

```text
Kalvi/
│
├── pom.xml
├── database.sql
│
└── src/
    └── main/
        ├── java/
        │   └── com/kalvi/
        │       ├── model/
        │       ├── dao/
        │       ├── service/
        │       ├── controller/
        │       │   └── admin/
        │       ├── filter/
        │       └── util/
        │
        ├── resources/
        │   ├── db.properties
        │   ├── messages.properties
        │   └── messages_ta.properties
        │
        └── webapp/
            ├── index.jsp
            ├── about.jsp
            ├── error.jsp
            ├── css/
            ├── js/
            ├── images/
            └── WEB-INF/
                ├── web.xml
                ├── jspf/
                ├── tags/
                └── views/
                    └── admin/
```

---

## 🗄️ Database Design

**Database Name:** `kalvi_db`

The database contains the following main tables:

| Table | Purpose |
|---|---|
| users | User authentication |
| students | Student information |
| admins | Admin information |
| course_categories | Course categories |
| courses | Course details |
| government_exams | Government exam information |
| exam_dates | Examination schedules |
| exam_centers | Examination centers |
| resources | Educational resources |
| libraries | Library information |
| notifications | Student notifications |
| saved_courses | Saved courses |
| saved_exams | Saved examinations |
| career_recommendations | Personalized career roadmaps |

Database relationships are maintained using primary keys, foreign keys, unique constraints, indexes, and cascading delete rules.

---

## 💻 Installation and Setup

### Prerequisites

Install the following software:

1. JDK 17 or above.
2. Apache Maven 3.8 or above.
3. MySQL Server 8.
4. Apache Tomcat 10.1.x.
5. Eclipse IDE or IntelliJ IDEA (optional).

**Important:** This project uses Jakarta EE 10 (`jakarta.*` packages). Use Tomcat 10.1.x, not Tomcat 9.

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Kalvi.git
```

### Step 2: Open the project

```bash
cd Kalvi
```

### Step 3: Configure MySQL

Create the database and import the SQL file:

```bash
mysql -u root -p < database.sql
```

Alternatively, import `database.sql` using MySQL Workbench.

### Step 4: Configure database credentials

Open:

`src/main/resources/db.properties`

Configure your database connection:

```properties
db.url=jdbc:mysql://localhost:3306/kalvi_db?allowPublicKeyRetrieval=true&useSSL=false&serverTimezone=UTC
db.username=root
db.password=YOUR_MYSQL_PASSWORD
```

Alternatively, configure the environment variables:

```text
KALVI_DB_URL
KALVI_DB_USER
KALVI_DB_PASSWORD
```

### Step 5: Build the project

Run:

```bash
mvn clean package
```

The WAR file will be generated inside:

```text
target/Kalvi.war
```

### Step 6: Deploy to Apache Tomcat

Copy `Kalvi.war` into:

```text
<TOMCAT_HOME>/webapps/
```

Start Tomcat on Windows:

```cmd
bin\startup.bat
```

### Step 7: Open the application

**Student Platform:**

http://localhost:8080/Kalvi/

**Admin Login:**

http://localhost:8080/Kalvi/admin/login

---

## 🔑 Demo Login Credentials

| Role | Email | Password |
|---|---|---|
| Admin | admin@kalvi.demo | Admin@123 |
| Student | Register through the application | Minimum 8 characters, including a letter and number |

The demo admin account is initialized automatically through `AppInitializer`.

**Security:** Change the default admin password after your first login. Never use demo credentials in a production deployment.

---

## 🧪 Test Cases

The following scenarios can be used to verify the application:

| No. | Test Scenario | Expected Result |
|---|---|---|
| 1 | Register with duplicate email | Email already registered |
| 2 | Register with weak password | Validation error |
| 3 | Login with incorrect password | Invalid credentials |
| 4 | Access student dashboard without login | Redirect to login |
| 5 | Student accesses admin dashboard | 403 Forbidden |
| 6 | Search and filter courses | Matching courses displayed |
| 7 | Save and unsave courses | Saved items updated |
| 8 | Generate career roadmap | Personalized recommendations |
| 9 | Check government exam eligibility | Eligible examinations displayed |
| 10 | Switch language | English/Tamil content changes |
| 11 | Admin manages courses and exams | CRUD operations successful |
| 12 | MySQL connection unavailable | Friendly database error page |
| 13 | Session inactive for 30 minutes | Session expires |

---

## 📌 Data Accuracy and Limitations

- Sample courses, examinations, dates, and libraries are demonstration data.
- Government examination dates are placeholders and are not official notifications.
- Official examination information must be verified through the respective government websites.
- Admin users can update examination information and mark verified details as official.
- Official sources and last-updated dates are displayed where verified information is entered.
- The platform is intended for educational and academic demonstration purposes.

---

## 🔮 Future Enhancements

- Email verification.
- Forgot password and password reset.
- CSRF protection.
- HikariCP database connection pooling.
- Additional regional languages.
- Government examination notification imports.
- College search and admission cut-off information.
- Interactive maps for nearby libraries.
- Automated unit and integration testing.

---

## 🎯 Project Objectives

1. Help students make informed decisions after completing 12th standard.
2. Provide centralized information about courses and career opportunities.
3. Simplify government examination eligibility checking.
4. Generate personalized career roadmaps.
5. Provide administrators with an efficient information management platform.

---


⭐ If you find this project useful, consider giving the repository a star!

**Project Domain:** Advanced Java | Web Application Development | Career Guidance
