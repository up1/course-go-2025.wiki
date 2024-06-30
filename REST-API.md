# REST API
* Working with [Go gin](https://github.com/gin-gonic/gin)
* Graceful shutdown
* Project structure
* Structured logging
* Testing
  * API testing
  * Handling testing
  * Unit testing
* Working with Docker
  * Dockerfile
  * Docker compose
* Working with database

## 0. Starter code
```
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	handler := setupHandler()

	server := &http.Server{
		Addr:    ":8080",
		Handler: handler,
	}

	server.ListenAndServe()
}

func setupHandler() *gin.Engine {
	router := gin.New()

	// This handler will match /health
	router.GET("/health", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"message": "healthy",
		})
	})
	return router
}
```

## 1. Working with Go gin
* REST API
* Gracefull shutdown
* Structured logging
```
package main

import (
	"context"
	"errors"
	"log"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	// Working with structured logging
	logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
	slog.SetDefault(logger)

	handler := setupHandler()

	server := &http.Server{
		Addr:    ":8080",
		Handler: handler,
	}

	// Wait for interrupt signal to gracefully shutdown the server with
	// a timeout of 5 seconds.
	done := make(chan os.Signal, 1)

	signal.Notify(done, syscall.SIGINT, syscall.SIGTERM)

	// Initializing the server in a goroutine so that
	// it won't block the graceful shutdown handling below
	go func() {
		if err := server.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
			log.Printf("error: %s\n", err)
		}
	}()

	<-done
	log.Println("Shutting down server...")

	// Close all database connection etc....
	/*
	  Insert Code
	*/
	log.Println("Waiting for 5 seconds before initiating shutdown...")
	time.Sleep(5 * time.Second)

	// The context is used to inform the server it has 5 seconds to finish
	// the request it is currently handling
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	if err := server.Shutdown(ctx); err != nil {
		logger.Info("Error while shutting down Server. Initiating force shutdown...", "Error", err.Error())
	} else {
		logger.Info("Server shutdown successfully", "error", "")
	}
}

func setupHandler() *gin.Engine {
	router := gin.New()

	// This handler will match /health
	router.GET("/health", func(c *gin.Context) {
		log.Print("Calling /health endpoint")
		c.JSON(http.StatusOK, gin.H{
			"message": "healthy",
		})
	})
	return router
}
```

## 2. Testing API with Go
* Use testify package

```
package main

import (
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/gin-gonic/gin"
	"github.com/stretchr/testify/assert"
)

func TestHealthEndpoint(t *testing.T) {
	// Set Gin to test mode
	gin.SetMode(gin.TestMode)

	// Setup the router, similar to how it's done in the main function
	router := setupHandler()

	// Create a response recorder to record the response
	w := httptest.NewRecorder()

	// Create a new request to the "/health" endpoint
	req, _ := http.NewRequest("GET", "/health", nil)

	// Serve the HTTP request
	router.ServeHTTP(w, req)

	// Check the status code is what we expect
	assert.Equal(t, http.StatusOK, w.Code)

	// Unmarshal the response body into a map
	var responseBody map[string]string
	err := json.Unmarshal(w.Body.Bytes(), &responseBody)
	if err != nil {
		t.Fatalf("Could not unmarshal response body: %v", err)
	}

	// Check the "message" field in the response body
	expectedMessage := "healthy"
	if assert.Contains(t, responseBody, "message", "Response body does not contain 'message' key") {
		assert.Equal(t, expectedMessage, responseBody["message"], "The 'message' field does not match")
	}
}
```

## 3. Working with Docker
* Write Dockerfile to create an image
  * [Multi-stages build](https://docs.docker.com/build/building/multi-stage/)
  * [Dockerfile :: best practices](https://docs.docker.com/build/building/best-practices/)
* Create docker-compose.yml
  * Health check

Dockerfile
```
FROM golang:1.22.4-alpine3.19 as builder

# Create and change to the app directory.
WORKDIR /app

# Retrieve application dependencies.
# This allows the container build to reuse cached dependencies.
# Copy go mod and sum files
COPY go.mod go.sum ./
# Download all dependencies. Dependencies will be cached if the go.mod and go.sum files are not changed
RUN go mod download

# Copy local code to the container image.
COPY . .

# Build the binary.
# -o myapp specifies the output name of the binary
RUN CGO_ENABLED=0 GOOS=linux go build -v -o api

FROM alpine:3.19
# Copy the binary to the production image from the builder stage.
COPY --from=builder /app/api /api
EXPOSE 8080
CMD ["/api"]
```

docker-compose.yml
```
services:
  api:
    build: 
      context: ./rest-api
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD", "wget", "--spider", "http://localhost:8080/health"]
      interval: 5s
      timeout: 5s
      retries: 3
      start_period: 2s
```

### Build image
```
$docker compose build api
```

### Create container with health check
```
$docker compose up -d api
$docker compose ps
NAME             IMAGE          COMMAND   SERVICE   CREATED         STATUS                   PORTS
workshop-api-1   workshop-api   "/api"    api       8 seconds ago   Up 8 seconds (healthy)   0.0.0.0:8080->8080/tcp


$docker compose logs --follow
```

### Delete all containers
```
$docker compose down
```
See log in docker 
* Graceful shutdown

## 4. Working with database
* MySQL
* [Driver for go](https://github.com/go-sql-driver/mysql)

### Create database connection
```
package api

import (
	"database/sql"
	"log"
	"os"

	_ "github.com/go-sql-driver/mysql"
)

const dbMaxIdleConns = 4
const dbMaxConns = 100

func NewDatabaseConnection() (*sql.DB, error) {
	db, err := sql.Open("mysql", os.Getenv("DB_URL"))

	if err != nil {
		return nil, err
	}

	db.SetMaxOpenConns(dbMaxConns)
	db.SetMaxIdleConns(dbMaxIdleConns)

	if err := db.Ping(); err != nil {
		log.Printf("Error pinging database: %v", err)
		return nil, err
	}
	log.Println("Database connection established")

	return db, nil
}
```

### Edit file `docker-compose.yml`
* Health check
* Environment management

```
services:
  api:
    build: 
      context: ./rest-api
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - DB_URL=app:secret@tcp(db)/demo_db
    healthcheck:
      test: ["CMD", "wget", "--spider", "http://localhost:8080/health"]
      interval: 5s
      timeout: 5s
      retries: 3
      start_period: 2s
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mysql:8.4.0
    environment:
      - MYSQL_ROOT_PASSWORD=secret
      - MYSQL_DATABASE=demo_db
      - MYSQL_USER=app
      - MYSQL_PASSWORD=secret
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 5s
      retries: 3
      start_period: 2s
```
