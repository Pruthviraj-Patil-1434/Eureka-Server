<div align="center">

# 🔍 Eureka Service Discovery Server

![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.11-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-2025.0.1-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)

> 🌐 **The central service registry for your microservices ecosystem.**
> Microservices register here and discover each other — no hard-coded URLs, no tight coupling.

</div>

---

## ✨ What is this?

This is a **Netflix Eureka Service Registry** built with Spring Cloud. It acts as a phone book 📖 for your microservices architecture — every service announces itself here at startup, and any service can look up others by name instead of IP address.

---

## 🛠️ Tech Stack

| 🔧 Component | 📦 Version |
|---|---|
| ☕ Java | 17 |
| 🍃 Spring Boot | 3.5.11 |
| ☁️ Spring Cloud | 2025.0.1 |
| 📡 Netflix Eureka Server | *(managed by Spring Cloud BOM)* |
| 🏗️ Build Tool | Maven + Maven Wrapper |

---

## 📁 Project Structure

```
eureka/
├── 📂 src/
│   ├── 📂 main/
│   │   ├── 📂 java/com/micro/eureka/
│   │   │   └── 📄 EurekaApplication.java      # 🚀 Main entry point
│   │   └── 📂 resources/
│   │       └── ⚙️  application.properties     # 🔧 Server configuration
│   └── 📂 test/
│       └── 📂 java/com/micro/eureka/
│           └── 🧪 EurekaApplicationTests.java # ✅ Context load test
├── 📄 pom.xml                                 # 📦 Maven build descriptor
└── 🔧 mvnw / mvnw.cmd                         # 🪄 Maven Wrapper scripts
```

---

## ⚙️ Configuration

Configured via `src/main/resources/application.properties`:

```properties
spring.application.name=eureka
server.port=8761
eureka.client.register-with-eureka=false
```

| 🔑 Property | 💡 What it does |
|---|---|
| `server.port=8761` | 📡 Standard default port for Eureka servers |
| `register-with-eureka=false` | 🚫 Stops the server from registering itself (it *is* the registry) |

---

## 🚀 Getting Started

### 📋 Prerequisites

- ✅ Java 17+
- ✅ Maven 3.x *(or just use the included Maven Wrapper — no install needed!)*

---

### ▶️ Run the Server

**🐧 Linux / macOS:**
```bash
./mvnw spring-boot:run
```

**🪟 Windows:**
```bash
mvnw.cmd spring-boot:run
```

🎉 Once started, the **Eureka Dashboard** is live at:

> **🌐 [http://localhost:8761](http://localhost:8761)**

---

### 📦 Build a JAR

```bash
./mvnw clean package
java -jar target/eureka-0.0.1-SNAPSHOT.jar
```

---

## 🔌 Registering a Microservice

Want another service to join the registry? It's two steps:

**1️⃣ Add the Eureka Client dependency to its `pom.xml`:**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

**2️⃣ Point it at this server in `application.properties`:**

```properties
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
```

✅ That's it — the service will auto-register on startup and appear in the dashboard!

---

## 🧪 Running Tests

```bash
./mvnw test
```

---

## 📚 Reference Documentation

- 📡 [Spring Cloud Netflix Eureka Server](https://docs.spring.io/spring-cloud-netflix/reference/spring-cloud-netflix.html#spring-cloud-eureka-server)
- 🗺️ [Service Registration & Discovery Guide](https://spring.io/guides/gs/service-registration-and-discovery/)
- 🏗️ [Spring Boot Maven Plugin](https://docs.spring.io/spring-boot/3.5.11/maven-plugin)

---
