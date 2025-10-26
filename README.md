# Java Web App with Jetty and Jersey

This is a simple Java web application using Jetty 12 as the server and Jersey 3.1.10 for JAX-RS API implementation.

## Project Structure

```
.
├── build.gradle          # Gradle build configuration
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/
│   │   │       ├── Main.java              # Server startup class
│   │   │       └── resource/
│   │   │           └── HelloResource.java # JAX-RS resource
│   │   └── resources/
│   │       └── web.xml                    # Servlet configuration
│   └── test/
│       ├── java/
│       └── resources/
├── run.bat               # Windows run script
├── run.sh                # Unix/Linux run script
└── README.md
```

## API Endpoint

### GET /api/hello

Returns a JSON response:

```json
{
  "message": "Hello, World!",
  "status": "success"
}
```

## Prerequisites

- Java 17 or higher
- Gradle (for building)

## Building the Application

```bash
gradle build
```

## Running the Application

### Using Gradle Application Plugin

```bash
gradle run
```

### Using Scripts

- Windows: `run.bat`
- Unix/Linux: `./run.sh`

The server will start on port 8080.

## Testing the Endpoint

Once the server is running, test the endpoint:

```bash
curl http://localhost:8080/api/hello
```

Expected response:
```json
{"message":"Hello, World!","status":"success"}
```

## Dependencies

- Jetty 12 (Server)
- Jersey 3.1.10 (JAX-RS implementation)
- Jackson (JSON processing)