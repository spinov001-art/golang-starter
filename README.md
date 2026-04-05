# Go Starter Template 🔵

Production-ready Go project template with clean architecture.

## Features

- **Go 1.22+** with modules
- **Chi router** — lightweight HTTP routing
- **sqlx** — SQL with struct scanning
- **zerolog** — Structured JSON logging
- **Docker** multi-stage build
- **Makefile** for common commands
- **GitHub Actions** CI

## Quick Start

```bash
git clone https://github.com/Spinov001/golang-starter.git my-api
cd my-api
make run
```

## Structure

```
├── cmd/
│   └── server/
│       └── main.go          # Entry point
├── internal/
│   ├── handler/             # HTTP handlers
│   │   ├── health.go
│   │   └── user.go
│   ├── service/             # Business logic
│   │   └── user.go
│   ├── repository/          # Database layer
│   │   └── user.go
│   ├── model/               # Data models
│   │   └── user.go
│   └── middleware/           # HTTP middleware
│       ├── logging.go
│       └── auth.go
├── pkg/                     # Public packages
│   └── config/
│       └── config.go
├── migrations/              # SQL migrations
├── Dockerfile
├── Makefile
├── go.mod
└── .github/workflows/ci.yml
```

## cmd/server/main.go

```go
package main

import (
    "log"
    "net/http"
    "os"

    "github.com/go-chi/chi/v5"
    "github.com/go-chi/chi/v5/middleware"
)

func main() {
    r := chi.NewRouter()
    r.Use(middleware.Logger)
    r.Use(middleware.Recoverer)
    r.Use(middleware.RequestID)

    r.Get("/health", func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte("ok"))
    })

    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    log.Printf("Server starting on :%s", port)
    log.Fatal(http.ListenAndServe(":"+port, r))
}
```

## Makefile

```makefile
.PHONY: run build test lint docker

run:
	go run cmd/server/main.go

build:
	go build -o bin/server cmd/server/main.go

test:
	go test ./... -v -race -cover

lint:
	golangci-lint run

docker:
	docker build -t my-api .

migrate-up:
	migrate -path migrations -database "$$DATABASE_URL" up

migrate-down:
	migrate -path migrations -database "$$DATABASE_URL" down
```

## Dockerfile

```dockerfile
# Build
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o server cmd/server/main.go

# Run
FROM alpine:3.19
RUN apk --no-cache add ca-certificates
WORKDIR /app
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

## Related

- [TypeScript Starter](https://github.com/Spinov001/typescript-starter) — Modern TS template
- [Python Project Template](https://github.com/Spinov001/python-project-template) — Python starter
- [FastAPI Starter](https://github.com/Spinov001/fastapi-starter-template) — Python API template
- [Awesome Starter Templates](https://github.com/Spinov001/awesome-starter-templates) — All templates

## Author

**Alex Spinov** — [GitHub](https://github.com/Spinov001) | [Portfolio](https://github.com/spinov001-art)

⭐ Star if useful!


---

## Need a Custom Tool Built?

I build **production-ready scrapers, APIs, and data tools** — 78+ deployed on Apify, 270+ open-source repos.

📧 **[spinov001@gmail.com](mailto:spinov001@gmail.com)** — **$250 flat rate, 48h delivery.** Describe your project, get a free estimate in 2 hours.

🔧 **[Browse 78+ ready-made tools on Apify →](https://apify.com/knotless_cadence)**

