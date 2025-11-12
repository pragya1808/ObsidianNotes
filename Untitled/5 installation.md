## Installation & Setup

##### 1. Clone the Repository
git clone https://github.com/hey-its-d2t2/Job-Portal.git  
cd Job-Portal

##### 2. Configure PostgreSQL Database
###### Create Database and User

```SQL
-- Connect to PostgreSQL  
psql -U postgres  
-- Create database  
CREATE DATABASE jobportal;  
-- Create user (optional, or use existing postgres user)  
CREATE USER jobportal_user WITH PASSWORD 'your_password';  
-- Grant privileges  
GRANT ALL PRIVILEGES ON DATABASE jobportal TO jobportal_user;  
-- Connect to the database  
\c jobportal  
-- Grant schema privileges  
GRANT ALL ON SCHEMA public TO jobportal_user;

--Run Database Scripts
The project includes SQL scripts in the `DB_Scripts` folder:
# Navigate to DB_Scripts folder  
cd DB_Scripts 
 
--Run the scripts (Windows)  
psql -h localhost -p 5433 -U postgres -d jobportal -f 00-create-user.sql  
psql -h localhost -p 5433 -U postgres -d jobportal -f 01-jobportal.sql  
​  
--Run the scripts (Linux/Mac)  
psql -h localhost -p 5432 -U postgres -d jobportal -f 00-create-user.sql  
psql -h localhost -p 5432 -U postgres -d jobportal -f 01-jobportal.sql
```
##### 3. Configure Application Properties
Edit `src/main/resources/application.properties`:
```python
# Application Name  
spring.application.name=Job Portal  
​  
# Database Configuration  
spring.datasource.url=jdbc:postgresql://localhost:5433/jobportal  
spring.datasource.username=postgres  
spring.datasource.password=your_password  
​  
# JPA Configuration  
spring.jpa.database=POSTGRESQL  
spring.jpa.show-sql=true  
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect  
spring.jpa.properties.hibernate.format_sql=true  
spring.jpa.properties.hibernate.hbm2ddl.auto=update  
​  
# Server Configuration  
server.port=8081  
server.tomcat.max-part-count=50
```

**Important Notes:**
- Change `spring.datasource.password` to your PostgreSQL password
- If PostgreSQL is running on default port, change `5433` to `5432`
- The `hibernate.hbm2ddl.auto=update` will create tables automatically
#### 4. Install Dependencies

```bash
# Using Maven  
mvn clean install  
​  
# Or using Maven Wrapper (Windows)  
mvnw.cmd clean install  
​  
# Or using Maven Wrapper (Linux/Mac)  
./mvnw clean install
```
