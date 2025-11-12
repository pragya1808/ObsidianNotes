## Project Structure

Job-Portal/  
├── src/  
│   ├── main/  
│   │   ├── java/com/jobportal/  
│   │   │   ├── config/              # Configuration classes  
│   │   │   │   ├── CustomAuthenticationSuccessHandler.java  
│   │   │   │   ├── MvcConfig.java  
│   │   │   │   └── WebSecurityConfig.java  
│   │   │   ├── controllers/         # MVC Controllers  
│   │   │   │   ├── JobPostActivityController.java  
│   │   │   │   ├── JobSeekerApplyController.java  
│   │   │   │   ├── JobSeekerProfileController.java  
│   │   │   │   ├── JobSeekerSaveController.java  
│   │   │   │   ├── RecruiterProfileController.java  
│   │   │   │   └── UsersController.java  
│   │   │   ├── entity/              # JPA Entities  
│   │   │   │   ├── Users.java  
│   │   │   │   ├── UsersType.java  
│   │   │   │   ├── JobSeekerProfile.java  
│   │   │   │   ├── RecruiterProfile.java  
│   │   │   │   ├── JobPostActivity.java  
│   │   │   │   ├── JobLocation.java  
│   │   │   │   ├── JobCompany.java  
│   │   │   │   ├── JobSeekerApply.java  
│   │   │   │   ├── JobSeekerSave.java  
│   │   │   │   └── Skills.java  
│   │   │   ├── repository/          # Data Access Layer  
│   │   │   │   ├── UsersRepository.java  
│   │   │   │   ├── UsersTypeRepository.java  
│   │   │   │   ├── JobSeekerProfileRepository.java  
│   │   │   │   ├── RecruiterProfileRepository.java  
│   │   │   │   ├── JobPostActivityRepository.java  
│   │   │   │   ├── JobSeekerApplyRepository.java  
│   │   │   │   └── JobSeekerSaveRepository.java  
│   │   │   ├── services/            # Business Logic  
│   │   │   │   ├── CustomUserDetailsService.java  
│   │   │   │   ├── UsersService.java  
│   │   │   │   ├── UsersTypeService.java  
│   │   │   │   ├── JobSeekerProfileService.java  
│   │   │   │   ├── RecruiterProfileService.java  
│   │   │   │   ├── JobPostActivityService.java  
│   │   │   │   ├── JobSeekerApplyService.java  
│   │   │   │   └── JobSeekerSaveService.java  
│   │   │   ├── util/                # Utility Classes  
│   │   │   │   ├── CustomUserDetails.java  
│   │   │   │   └── FileUploadUtil.java  
│   │   │   └── JobPortalApplication.java  # Main Application  
│   │   └── resources/  
│   │       ├── application.properties     # App Configuration  
│   │       ├── static/                    # Static Resources  
│   │       │   ├── css/  
│   │       │   ├── js/  
│   │       │   ├── fonts/  
│   │       │   ├── assets/  
│   │       │   └── summernote/  
│   │       └── templates/                 # Thymeleaf Templates  
│   │           ├── index.html  
│   │           ├── login.html  
│   │           ├── register.html  
│   │           ├── dashboard.html  
│   │           ├── job-seeker-profile.html  
│   │           ├── recruiter_profile.html  
│   │           ├── add-jobs.html  
│   │           ├── job-details.html  
│   │           ├── saved-jobs.html  
│   │           └── global-search.html  
│   └── test/                              # Test Classes  
│       └── java/com/jobportal/  
├── DB_Scripts/                            # Database Scripts  
│   ├── 00-create-user.sql  
│   └── 01-jobportal.sql  
├── target/                                # Build Output  
├── photos/                                # Uploaded Files (auto-created)  
│   ├── candidate/  
│   └── recruiter/  
├── mvnw                                   # Maven Wrapper (Unix)  
├── mvnw.cmd                               # Maven Wrapper (Windows)  
├── pom.xml                                # Maven Configuration  
└── README.md                              # This File