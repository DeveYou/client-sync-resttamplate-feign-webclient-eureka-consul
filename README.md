# Microservices Project: Cars Management System

This project is a practical demonstration of a Microservices Architecture using Java, Spring Boot, and Spring Cloud. It showcases various communication patterns between microservices, service discovery with Eureka and Consul, and client-side load balancing.

## 🏗️ Project Architecture

The system consists of the following microservices:

| Service Name | Port | Description | Technologies |
| :--- | :--- | :--- | :--- |
| **Discovery Service** | `8761` | Acts as the Service Registry (Eureka Server). | Spring Cloud Netflix Eureka |
| **Service Voiture** | `8082` | A backend service managing car data (Provider). Registers with Consul. | Spring Boot, H2 Database, Consul Discovery |
| **Service Client** | `8081` | A client service (Consumer) that fetches data from Service Voiture. Registers with Consul. | Spring Boot, OpenFeign, RestTemplate, WebClient, Consul Discovery |

## 🛠️ Technologies Used

- **Java 17**
- **Spring Boot 3.5.9**
- **Spring Cloud 2025.0.1**
- **Service Discovery**: Netflix Eureka & HashiCorp Consul
- **Inter-service Communication**:
    - **OpenFeign**: Declarative REST Client.
    - **RestTemplate**: Synchronous REST Client.
    - **WebClient**: Non-blocking, reactive client.

## 🚀 Getting Started

### Prerequisites
- **Java 17** or higher installed.
- **Maven** installed.
- **Consul** agent running locally (default port `8500`).

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/your-repo/microservices-project.git
    cd microservices-project
    ```

2.  **Start Consul Agent** (Required for `service-client` and `service-voiture`):
    ```bash
    consul agent -dev
    ```

### Running the Services

It is recommended to run the services in the following order:

1.  **Discovery Service**:
    ```bash
    cd discovery-service
    mvn spring-boot:run
    ```

2.  **Service Voiture**:
    ```bash
    cd service-voiture
    mvn spring-boot:run
    ```

3.  **Service Client**:
    ```bash
    cd service-client
    mvn spring-boot:run
    ```

## 🔌 API Endpoints

### Service Client (`localhost:8081`)

These endpoints demonstrate fetching car data from `Service Voiture` using different clients.

| Method | Endpoint | Description | Implementation |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/clients/{id}/car/feign` | Get cars using OpenFeign | `CarFeignClient` |
| `GET` | `/api/clients/{id}/car/rest` | Get cars using RestTemplate | `RestTemplate` |
| `GET` | `/api/clients/{id}/car/webclient` | Get cars using WebClient | `WebClient` |

## 📝 Configuration Notes

- **Hybrid Discovery**: This project demonstrates a hybrid approach where:
    - `discovery-service` is a standard Eureka Server.
    - `service-voiture` and `service-client` are configured to use Consul for discovery.
- **Database**: `service-voiture` uses H2 in-memory database.
