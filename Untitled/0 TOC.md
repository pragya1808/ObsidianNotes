# Job Portal - Complete Job Recruitment Platform

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.0-brightgreen.svg)](https://spring.io/projects/spring-boot) [![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/) [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18.0-blue.svg)](https://www.postgresql.org/) [![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A modern, full-featured job portal web application built with Spring Boot 3.5, enabling seamless interaction between job seekers and recruiters. The platform provides comprehensive features for job posting, application management, profile management, and advanced search capabilities.

---
## Table of Contents

- [Features](#-features)
- [Technologies Used](#-technologies-used)
- [Architecture](#-architecture)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [Database Configuration](#-database-configuration)
- [Running the Application](#-running-the-application)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Screenshots](#-screenshots)
- [Recent Updates](#-recent-updates)
- [Troubleshooting](#-troubleshooting)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)
---


## Recent Updates
#### Version 1.1.0 (November 2025)
#### Major Features Added
- **Profile Picture Upload**: Job seekers and recruiters can now upload profile pictures
    - Automatic file management in `photos/candidate/` and `photos/recruiter/` directories
    - Fallback avatar with user initials when no photo is uploaded
    - Proper Thymeleaf integration for image display
- **Delete Job Functionality**: Recruiters can now delete job posting
    - Cascade deletion of related applications and saved jobs
    - Transactional integrity with proper foreign key handling
    - Fixed constraint violation issues
#### Technical Improvements
- **Upgraded to Spring Boot 3.5.0**: Latest stable version with improved performance
- **Upgraded Spring Framework to 6.2.x**: Managed by Spring Boot parent
- **Fixed Entity Relationships**: Removed inappropriate `CascadeType.ALL` from `JobSeekerApply` and `JobSeekerSave`
- **Optimistic Locking Fix**: Resolved detached entity issues in job save functionality
- **SQL Query Optimization**: Fixed GROUP BY clause in recruiter jobs query
- **Thymeleaf Syntax Improvements**: Fixed onclick and image src attribute handling
#### Bug Fixes
- Fixed port conflict issues (now running on 8081)
- Fixed PostgreSQL GROUP BY clause error in `JobPostActivityRepository`
- Fixed optimistic locking error in `JobSeekerSave` entity
- Fixed profile picture display across all templates
- Added placeholder to user type dropdown for better UX
- Fixed file upload paths for Windows compatibility
#### Database Changes
- Updated schema to support profile pictures
- Added proper foreign key constraints
- Improved indexing for better query performance
---

## Troubleshooting

#### Common Issues and Solutions
#### 1. Port Already in Use
```
Error: Port 8081 is already in use
```
**Solution:**
- Change port in `application.properties`: `server.port=8082`
- Or kill the process using port 8081:
```bash
# Windows  
netstat -ano | findstr :8081  
taskkill /PID <PID> /F  
​  
# Linux/Mac  
lsof -ti:8081 | xargs kill -9
```
#### 2. Database Connection Refused
```
Error: Connection to localhost:5433 refused
```
**Solution:**
- Ensure PostgreSQL is running: `pg_ctl status`
- Check if PostgreSQL is on correct port (default is 5432)
- Verify credentials in `application.properties`
- Check firewall settings
#### 3. Foreign Key Constraint Violation
```
Error: violates foreign key constraint
```
**Solution:**
- Already fixed in latest version with proper cascade deletion
- Ensure you have the latest entity classes without inappropriate `CascadeType.ALL`
#### 4. File Upload Issues
```
Error: Could not create directory or save file
```
**Solution:**
- Ensure the application has write permissions in the project directory
- The `photos/` directory is auto-created, but check permissions
- For production, configure external file storage path
#### 5. Thymeleaf Template Errors
```
Error: Could not parse template
```
**Solution:**
- Check Thymeleaf syntax (use `th:` prefix)
- Ensure proper XML/HTML structure
- Validate attribute values are properly quoted
#### 6. Maven Build Failures
```
Error: Failed to execute goal
```
**Solution:**
```bash
# Clean and rebuild  
mvn clean install -U  
​  
# Skip tests if failing  
mvn clean install -DskipTests  
​  
# Clear local Maven cache if needed  
rm -rf ~/.m2/repository

```
#### 7. Hibernate Schema Issues
```
Error: Table doesn't exist or column not found
```
**Solution:**
- Set `spring.jpa.properties.hibernate.hbm2ddl.auto=create` (caution: drops existing data)
- Or manually run the SQL scripts from `DB_Scripts/`
- Check if database migrations are needed
---
## Future Enhancements
#### Planned Features (Roadmap)
#### Phase 1: Core Improvements
- [ ]  **Email Notifications**
    - Email verification on registration
    - Job application confirmations
    - New application alerts for recruiters
- [ ]  **Advanced Search**
    - Salary range filtering
    - Experience level filtering
    - Skills-based matching
    - Company size filtering
- [ ]  **Application Tracking**
    - Application status updates (Pending, Reviewed, Interview, Rejected, Accepted)
    - Timeline view of application progress
    - Notifications on status changes
#### Phase 2: Enhanced Features
- [ ]  **Messaging System**
    - Real-time chat between recruiters and candidates
    - Interview scheduling via messages
    - Automated message templates
- [ ]  **Resume Builder**
    - Built-in resume creation tool
    - Multiple template options
    - Export to PDF
- [ ]  **Company Pages**
    - Detailed company profiles
    - Company reviews and ratings
    - Employee testimonials
- [ ]  **Job Recommendations**
    - AI-based job matching
    - Personalized job suggestions
    - Similar jobs feature
#### Phase 3: Advanced Features
- [ ]  **Analytics Dashboard**
    - Recruiter: Application statistics, view counts, conversion rates
    - Job Seeker: Application success rate, profile views
    - Admin: Platform usage metrics
- [ ]  **Video Interviews**
    - Integrated video interview scheduling
    - Recorded video introductions
    - Screen sharing for technical interviews
- [ ]  **Skill Assessments**
    - Online coding challenges
    - Skill verification tests
    - Certification integration
- [ ]  **Social Integration**
    - LinkedIn profile import
    - Share job postings on social media
    - Social login (Google, LinkedIn)
#### Phase 4: Enterprise Features
- [ ]  **Admin Panel**
    - User management
    - Content moderation
    - Platform analytics
    - Payment management
- [ ]  **Premium Features**
    - Featured job postings
    - Boosted applications
    - Advanced analytics
    - Priority support
- [ ]  **API Development**
    - RESTful API for third-party integrations
    - Webhook support
    - API documentation with Swagger
- [ ]  **Mobile Application**
    - Native Android/iOS apps
    - Push notifications
    - Offline mode
---

## Contributing

We welcome contributions from the community! Here's how you can help:
#### How to Contribute
1. **Fork the Repository**
    git clone https://github.com/your-username/Job-Portal.git  
    cd Job-Portal
2. **Create a Feature Branch**
    git checkout -b feature/your-feature-name
3. **Make Your Changes**
    - Write clean, well-documented code
    - Follow existing code style and conventions
    - Add tests for new features
    - Update documentation as needed
4. **Commit Your Changes**
    git add .  
    git commit -m "Add: Brief description of your changes"
5. **Push to Your Fork**
    git push origin feature/your-feature-name
6. **Create a Pull Request**
    - Go to the original repository
    - Click "New Pull Request"
    - Select your feature branch
    - Describe your changes in detail
#### Contribution Guidelines
- **Code Style**: Follow Java naming conventions and Spring Boot best practices
- **Documentation**: Update README and code comments
- **Testing**: Add unit tests for new features
- **Commits**: Use clear, descriptive commit messages
- **Issues**: Check existing issues before creating new ones
#### Areas for Contribution
- Bug fixes
- New features from the roadmap
- Documentation improvements
- UI/UX enhancements
- Performance optimizations
- Test coverage improvements
- Internationalization (i18n)
---

## Acknowledgments

- Spring Boot team for the excellent framework
- Bootstrap team for the responsive CSS framework
- PostgreSQL community for the robust database
- All contributors and supporters of this project

---

## Support
If you encounter any issues or have questions
1. **Check Documentation**: Review this README and inline code comments
2. **Search Issues**: Look through [existing issues](https://github.com/hey-its-d2t2/Job-Portal/issues)
3. **Create New Issue**: If your problem is unique, [open a new issue](https://github.com/hey-its-d2t2/Job-Portal/issues/new)
4. **Contact**: Reach out via GitHub or email
---

## Project Stats
- **Language**: Java 21
- **Framework**: Spring Boot 3.5.0
- **Database**: PostgreSQL 18.0
- **Status**: Active Development
- **Version**: 1.1.0
- **Last Updated**: November 2025
---

## Learning Resources

This project demonstrates:
- Spring Boot 3.x application development
- Spring Security authentication and authorization
- Spring Data JPA with Hibernate
- Thymeleaf server-side templating
- RESTful API design principles
- MVC architecture pattern
- Database design and normalization
- File upload and management
- Role-based access control
Great for learning modern Java web development!

---

