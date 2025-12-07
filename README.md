
# SkillMatch (Work in Progress)

SkillMatch is a fullstack project I'm building as a personal portfolio project.  
The idea is to create a platform where users can register their skills and interests and get matched with relevant projects, jobs or other users.

This project is still **under development**, but the structure and core technologies are already in place.

---

## ⚙️ Tech Stack

**Frontend (FRONTEND/)**  
- Next.js  
- TypeScript  
- React  
- Tailwind CSS  
- ESLint  
- PostCSS  

**Backend (BACKEND/)**  
- Java  
- Spring Boot  
- Maven  

---

## 📂 Project Structure

```text
SkillMatch_GIT
 ├── BACKEND/        # Spring Boot backend
 │    ├── src/
 │    ├── pom.xml
 │    ├── mvnw / mvnw.cmd
 │    └── .gitignore, .gitattributes, HELP.md
 │
 ├── FRONTEND/       # Next.js frontend
 │    ├── src/
 │    ├── public/
 │    ├── package.json
 │    ├── package-lock.json
 │    └── config files (Next, Tailwind, ESLint, TS)
 │
 ├── package.json
 ├── package-lock.json
 ├── .gitignore
 └── README.md

🚀 Running the Project (Development)
Backend

cd BACKEND
./mvnw spring-boot:run     # Mac / Linux
# or:
mvnw.cmd spring-boot:run   # Windows

Backend default URL:
➡️ http://localhost:8080

Frontend
cd FRONTEND
npm install       # First time only
npm run dev

Frontend default URL:
➡️ http://localhost:3000

📌 Status

This project is an early work in progress, built alongside my studies.
The current focus is on:

Setting up a clean fullstack structure

Designing the domain model (users, skills, matches, etc.)

Implementing authentication and basic APIs in Spring Boot

Building the first UI screens in Next.js

Connecting frontend ↔ backend

More features and documentation will be added over time.

📄 License

This project is open for learning and portfolio purposes.
Feel free to explore or fork the repository.