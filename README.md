# Salus

Salus is a **sports community and forum application** designed to promote healthy lifestyles through social interaction.  
The platform encourages users to participate in sports-related discussions, share experiences, and stay motivated through community engagement and gamified elements.

---

## Features

- User registration and authentication
- Sports-related discussion forums
- Post creation, browsing, and interaction
- Community-driven communication for fitness enthusiasts
- Gamified interaction elements to enhance engagement
- Clean, energetic, and responsive user interface

---

## Tech Stack

### Frontend
- HTML / CSS / JavaScript
- Vue.js
- UniApp (for multi-platform support)

### Backend
- Spring Boot
- MVC architecture
- RESTful API design
- Spring Validation for request validation and security

### Database
- Relational database for user data, posts, and interactions

### Deployment
- Cloud-based deployment environment (as described in the project report)

---

## Project Structure
Salus/
├── frontend/
│ ├── Vue / UniApp source code
│ └── UI components and pages
├── backend/
│ ├── Spring Boot application
│ ├── Controller / Service / DAO layers
│ └── REST API modules
└── database/
└── Database schema and data storage


## How to Run

### Backend (Spring Boot)
1. Open the backend project in an IDE (e.g. IntelliJ IDEA)
2. Ensure Java and Maven are installed
3. Configure database connection in:
   - `application.yml` or `application.properties`
4. Run the Spring Boot application
5. The backend server will start and expose RESTful APIs

---

### Frontend (Vue / UniApp)
1. Install Node.js
2. Install dependencies:
   ```bash
   npm install
3.Start the development server:
   npm run serve
4.Access the application via browser or target platform

## Usage
Register a new account or log in
Browse sports-related discussion topics
Create posts and interact with other users
Share fitness experiences and participate in community discussions
Use the platform as a social motivation tool for maintaining an active lifestyle

## Development Approach
Agile development using Scrum methodology
Iterative development with continuous testing
Clear separation of frontend and backend responsibilities
Emphasis on usability, scalability, and maintainability

## Notes
Salus focuses on community motivation, not traditional fitness tracking
The system is designed to be extensible for future features
UI design emphasizes clarity, energy, and user engagement


## License
This project was developed for academic and research purposes.
Reuse and extension are permitted for learning and non-commercial use.
