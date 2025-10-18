# UShort

**UShort** is a simple and efficient URL Shortener built using Spring Boot and PostgreSQL. It allows users to convert long URLs into short, easy-to-share links. This project demonstrates backend URL shortening logic, persistence with a relational database, and a basic web interface.

## Features

- Shorten long URLs to a unique, compact code
- Redirect to the original URL when accessing the short link
- Web interface for submitting and displaying URLs
- RESTful API endpoints
- Persistent storage using PostgreSQL
- Containerized setup with Docker Compose

## Tech Stack

- **Backend:** Java, Spring Boot
- **Database:** PostgreSQL
- **Frontend:** HTML, CSS
- **Build/Dependency:** Maven

## Getting Started

### Prerequisites

- Java 17 or newer
- Maven
- Docker & Docker Compose (for containerized setup)

### Clone the Repository

```bash
git clone https://github.com/Dhruv629/UShort.git
cd UShort
```

### Configuration

Update database credentials in `src/main/resources/application.properties` if needed.

### Running with Docker Compose

The project includes a `compose.yaml` file for easy startup:

```bash
docker compose up --build
```

This will start both the Spring Boot application and a PostgreSQL database.

### Running Locally

1. Make sure PostgreSQL is running, and create a database (e.g., `ushort`).
2. Update your `application.properties` with your DB config.
3. Build and run:

```bash
./mvnw spring-boot:run
```

## Usage

### Web UI

Visit `http://localhost:8080` (default) to access the web interface. Enter a long URL to generate a short link.

### API Endpoints

- **POST /api/shorten**
  - Request Body: `{ "url": "https://example.com" }`
  - Response: `{ "shortUrl": "http://localhost:8080/abc123" }`

- **GET /{shortCode}**
  - Redirects to the original long URL.

#### Example cURL

```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"url": "https://example.com"}' \
  http://localhost:8080/api/shorten
```

## Project Structure

- `src/` - Java source code (Spring Boot application)
- `compose.yaml` - Docker Compose config for app & database
- `pom.xml` - Maven build file

## Contributing

Contributions are welcome! Please open an issue or pull request for suggestions or improvements.

## License

This project currently does not have a license. See `LICENSE` if added.

---

**Author:** [Dhruv629](https://github.com/Dhruv629)
