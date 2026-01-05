# TP26 - Docker Containerization

## 📋 Description

Containerized microservices deployment using Docker and Docker Compose. Multi-stage builds for optimized images with health checks and networking.

## 🛠️ Technologies

| Technology | Purpose |
|------------|--------|
| Docker | Containerization |
| Docker Compose | Multi-container orchestration |
| Spring Boot | Application Framework |
| PostgreSQL | Database |
| Multi-stage Builds | Image optimization |

## 📁 Project Structure

```
TP26-Microservices/
├── book-service/
│   ├── src/main/java/
│   │   └── web/BookController.java
│   └── Dockerfile           # Multi-stage build
├── pricing-service/
│   ├── src/main/java/
│   └── Dockerfile
├── docker-compose.yml       # Service orchestration
└── README.md
```

## 🚀 Getting Started

```bash
git clone https://github.com/CHAKRAhossam/TP26_ArchitectureMS.git
cd TP26_ArchitectureMS

# Build and run
docker-compose up --build
```

Services available at:
- Book Service: `http://localhost:8081`
- Pricing Service: `http://localhost:8082`

## 👤 Author

**CHAKRA Hossam**

## 📸 Screenshots
<img width="1648" height="1015" alt="image" src="https://github.com/user-attachments/assets/94d49eb6-a4d2-497d-a987-8f6c772765f1" />
<img width="1413" height="834" alt="image" src="https://github.com/user-attachments/assets/cddc9879-ebe1-4781-8686-b589010a28d2" />
<img width="1419" height="777" alt="image" src="https://github.com/user-attachments/assets/dd3dfcb4-0420-42fb-91e8-bf9d058df45f" />
<img width="1443" height="857" alt="image" src="https://github.com/user-attachments/assets/8c58ff8e-adad-47b3-a260-df3e0730a3b1" />
