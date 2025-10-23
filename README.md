# 🧩 To-Do App (Docker Compose Setup)

This project is a full-stack **To-Do Application** powered by **Docker Compose**, combining the **frontend** (React) and **backend** (Spring Boot) services for easy setup and deployment.

---

## 🚀 Prerequisites

Before getting started, ensure you have the following installed:

- [Git](https://git-scm.com/downloads)  
- [Docker](https://www.docker.com/get-started)  
- [Docker Compose](https://docs.docker.com/compose/install/)  

---

## 📥 Clone the Repository

Clone the main Docker Compose repository:

```bash
git clone https://github.com/HiranSasitha/docker-compose-to-do-app.git
```

Move into the project folder:

```bash
cd docker-compose-to-do-app
```

---

## 🧱 Project Structure

Inside this folder, you should have the following structure after setup:

```
docker-compose-to-do-app/
│
├── docker-compose.yml
│
├── to-do-app-frontEnd/     ← React Frontend
│   └── (Cloned separately)
│
└── to-do-app-backend/      ← Spring Boot Backend
    └── (Cloned separately)
```

---

## 🧩 Clone Frontend and Backend

Inside the `docker-compose-to-do-app` folder, clone both repositories:

```bash
# Clone Frontend
git clone https://github.com/HiranSasitha/to-do-app-frontEnd.git

# Clone Backend
git clone https://github.com/HiranSasitha/to-do-app-backend.git
```

---

## 🐳 Build and Run Using Docker Compose

Once the frontend and backend are cloned, build and start all containers:

```bash
docker-compose up --build
```

This command will:
- Build Docker images for the frontend and backend
- Start both containers together

---

## 🌐 Access the Application

Once the containers are running:

- **Frontend (React App):** http://localhost:3000  
- **Backend (Spring Boot API):** http://localhost:8080  

---

## 🧹 Stop the Containers

To stop and remove running containers:

```bash
docker-compose down
```

---

## ⚙️ Troubleshooting

If you make changes and want to rebuild from scratch:

```bash
docker-compose down -v --rmi all --remove-orphans
docker-compose up --build
```

---

## 🧑‍💻 Author

**Hiran Sasitha**    
🔗 [GitHub Profile](https://github.com/HiranSasitha)
