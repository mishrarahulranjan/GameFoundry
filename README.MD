
# 🎮 GameFoundry

GameFoundry is an AI-powered platform that generates fully playable web games from simple text prompts.

Using **Spring AI**, the platform creates complete browser-based games built with:

- HTML
- CSS
- Vanilla JavaScript

The application includes a modern React frontend and a Spring Boot backend, packaged together as a single deployable application.

---

## 🚀 Features

- 🧠 AI-powered game generation
- 🎨 Generates complete HTML, CSS, and JavaScript
- 📦 Automatic ZIP bundling of generated games
- 🖥 Modern React UI
- 🏗 Clean multi-module Gradle architecture
- 📦 Single executable Spring Boot JAR

---

## 🏗 Project Structure

```

gamefoundry/
│
├── gamefoundry-api/        # Spring Boot application (REST controllers)
├── gamefoundry-service/    # Business logic + Spring AI integration
├── gamefoundry-core/       # Shared domain models & DTOs
├── gamefoundry-ui/         # React frontend (built via Gradle)
│
├── settings.gradle
└── build.gradle

````

### Module Responsibilities

| Module | Responsibility |
|--------|---------------|
| gamefoundry-api | REST endpoints, configuration, application entry point |
| gamefoundry-service | Game generation logic, AI orchestration, bundling |
| gamefoundry-core | Shared models, DTOs, interfaces |
| gamefoundry-ui | React user interface |

---

## ⚙️ Tech Stack

### Backend
- Java 21+
- Spring Boot 3+
- Spring AI
- Gradle (Multi-module)

### Frontend
- React (Vite)
- Built automatically during Gradle build

---

## 🛠 Build Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/gamefoundry.git
cd gamefoundry
````

### 2. Build the Project

```bash
./gradlew clean build
```

This will:

* Install UI dependencies
* Build the React application
* Copy UI build into Spring Boot static resources
* Create a single executable JAR

---

## ▶️ Run the Application

```bash
java -jar gamefoundry-api/build/libs/gamefoundry-api-0.0.1-SNAPSHOT.jar
```

Then open:

```
http://localhost:8080
```

---

## 🔄 Development Mode

### Backend

```bash
./gradlew :gamefoundry-api:bootRun
```

### UI (Optional Separate Dev Mode)

```bash
cd gamefoundry-ui
npm install
npm run dev
```

---

## 📦 Deployment

GameFoundry builds into a single executable Spring Boot JAR.

You can deploy it to:

* Docker
* Kubernetes
* AWS / Azure / GCP
* Traditional VM environments

---

## 🧠 Roadmap

* User authentication
* Saved game projects
* Personalized AI game styles
* Subscription plans
* Game template marketplace
* Multi-model AI support

---

## 🎯 Vision

GameFoundry makes game creation accessible to everyone — especially adults 40+ — by transforming imagination into instantly playable browser games.

