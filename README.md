# 🏏 IPL Dashboard

A full stack web application to browse IPL teams, their latest matches, win/loss ratio and season-wise match history (2008–2020). Built with a **Spring Boot** REST back end and a **React** front end.

> Built by following the Java Brains course *Full Stack Development with Spring Boot and React* ([original project](https://github.com/koushikkothagal/ipl-dashboard)).

## 📸 Screenshots

### Team Page
![Team Page](/README/team-page.jpg)

### Matches Page
![Matches Page](/README/matches-page.jpg)

## ✨ Features

- **Home page** listing all IPL teams
- **Team page** with the 4 latest matches and a win/loss pie chart
- **Matches page** showing every match a team played in a selected season, with a year selector
- Match data loaded from a CSV file into the database at startup using a **Spring Batch** job

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Back end | Java 11, Spring Boot, Spring Web (REST) |
| Data loading | Spring Batch (reader → processor → writer) |
| Persistence | Spring Data JPA, JPQL, HSQLDB (in-memory) |
| Front end | React 17, React Router, SCSS, react-minimal-pie-chart |
| Build | Maven, npm |

## 🏗️ Architecture

```
match-data.csv ──► Spring Batch job ──► HSQLDB (Match, Team tables)
                    (MatchDataProcessor)        │
                                                ▼
React SPA  ◄──── JSON ────  TeamController (REST API)
(HomePage, TeamPage,        MatchRepository / TeamRepository
 MatchPage)
```

## 🔌 REST API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/team` | List all teams |
| GET | `/team/{teamName}` | Team details with its 4 latest matches |
| GET | `/team/{teamName}/matches?year={year}` | All matches of a team in a given season |

## 🚀 Getting Started

**Prerequisites:** JDK 11+, Node.js and npm

**Back end**
```bash
git clone https://github.com/abhi1185-code/ipl-dashboard.git
cd ipl-dashboard
./mvnw spring-boot:run        # on Windows: mvnw.cmd spring-boot:run
```
The API runs at http://localhost:8080. The built React app is also served from `src/main/resources/public`, so the full app is available at the same address.

**Front end (development mode)**
```bash
cd src/frontend
npm install
npm start
```
Set `REACT_APP_API_ROOT_URL` in `src/frontend/.env` to the back-end URL (for example `http://localhost:8080`).

## 📊 Dataset

[IPL Complete Dataset (2008–2020)](https://www.kaggle.com/patrickb1912/ipl-complete-dataset-20082020) on Kaggle.

## 👤 Author

**Abhishek Verma** — [GitHub](https://github.com/abhi1185-code) · abhi.newgbu1185@gmail.com
