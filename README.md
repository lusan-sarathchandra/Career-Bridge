CareerBridge
A student skill assessment and internship matching website, built with HTML, CSS and JavaScript as an academic demo (2022/ICTS/16).
Features
Student, employer and admin dashboards
Explainable skill matching and skill-gap suggestions
Active vacancies page with job categories
Demo blog and job posting form
Dark and light themes
Demo SQL database scripts and SQL export
Run
Open `index.html` in a browser. Internet access is needed for fonts, icons and charts.
Demo accounts
Role	Email	Password
Student	student@careerbridge.demo	student123
Employer	employer@careerbridge.demo	employer123
Admin	admin@careerbridge.demo	admin123
Matching
Final score = 80% weighted skill score + 20% portfolio similarity. Without portfolio projects, only the skill score is used.
Database
In `database/`, run `schema.sql`, `seed.sql`, then `queries.sql`. `blog.sql` and `job_portal.sql` are separate examples. The website stores its data in the browser (LocalStorage) and is not connected to these databases.
Limitations
Demo only: no secure authentication or server.
License
MIT. See `LICENSE`.
