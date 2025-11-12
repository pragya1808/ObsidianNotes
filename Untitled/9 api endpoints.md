## API Endpoints

#### Authentication
- `GET /` - Home page
- `GET /register` - User registration page
- `POST /register/new` - Register new user
- `GET /login` - Login page
- `POST /login` - Authenticate user
- `GET /logout` - Logout user
#### Job Seeker
- `GET /dashboard/` - Job seeker dashboard with job listings
- `GET /job-seeker-profile/` - View/edit profile
- `POST /job-seeker-profile/addNew` - Create/update profile
- `GET /job-details-apply/{id}` - View job details
- `POST /job-details/apply/{id}` - Apply to a job
- `POST /job-details/save/{id}` - Save a job
- `GET /saved-jobs/` - View all saved jobs
#### Recruiter
- `GET /dashboard/` - Recruiter dashboard with posted jobs
- `GET /recruiter-profile/` - View/edit recruiter profile
- `POST /recruiter-profile/addNew` - Create/update recruiter profile
- `GET /dashboard/add` - Add new job page
- `POST /dashboard/addNew` - Create new job posting
- `POST /dashboard/edit/{id}` - Edit job posting
- `POST /dashboard/deleteJob/{id}` - Delete job posting
### Search
- `GET /global-search/` - Search jobs with filters
    - Query params: `job`, `location`, `partTime`, `fullTime`, `freelance`, `internShip`, `remoteOnly`, `officeOnly`, `partialRemote`, `today`, `days7`, `days30`