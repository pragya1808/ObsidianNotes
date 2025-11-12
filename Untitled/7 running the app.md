## Running the Application

#### Option 1: Using Maven

```bash
# Run the application  
mvn spring-boot:run  
​  
# Or with Maven Wrapper (Windows)  
mvnw.cmd spring-boot:run  
​  
# Or with Maven Wrapper (Linux/Mac)  
./mvnw spring-boot:run
```

#### Option 2: Using JAR File

```bash
# Build the JAR  
mvn clean package -DskipTests  
​  
# Run the JAR  
java -jar target/jobportal-0.0.1-SNAPSHOT.jar
```

#### Option 3: Using IDE
1. Import the project as a Maven project
2. Locate `JobPortalApplication.java` in `src/main/java/com/jobportal/`
3. Right-click and select "Run" or "Debug"
#### Access the Application
Once the application starts successfully:
- **URL**: [http://localhost:8081](http://localhost:8081/)
- **Port**: 8081 (configurable in `application.properties`)
- **Context Path**: `/`
#### Default Users (if using seed data)
Create users through the registration page:
- **Job Seeker Registration**: [http://localhost:8081/register](http://localhost:8081/register)
- **Recruiter Registration**: [http://localhost:8081/register](http://localhost:8081/register)