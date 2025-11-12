## Database Configuration

#### Database Schema
The application uses the following main tables:
- `users` - Core user authentication and details
- `users_type` - User roles (Job Seeker, Recruiter)
- `job_seeker_profile` - Extended profile for job seekers
- `recruiter_profile` - Extended profile for recruiters
- `job_post_activity` - Job postings
- `job_location` - Job location details
- `job_company` - Company information
- `job_seeker_apply` - Job applications
- `job_seeker_save` - Saved/bookmarked jobs
- `skills` - Job seeker skills
#### Entity Relationships
![[Pasted image 20251107120725.png]]

#### Hibernate Auto-Configuration
The application uses `spring.jpa.properties.hibernate.hbm2ddl.auto=update`, which:
- Creates tables if they don't exist
- Updates existing table structure
- Preserves existing data
For production, consider using `validate` or managing schema with Flyway/Liquibase.