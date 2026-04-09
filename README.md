# GO-SERVER

A simple Go HTTP server with static file serving and form handling.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Structure](#project-structure)
- [HTTP Routes](#http-routes)
- [Running the Server](#running-the-server)
- [Code Documentation](#code-documentation)

---

## Project Overview

**GO-SERVER** is a lightweight HTTP server built with Go that demonstrates:
- Static file serving using `http.FileServer`
- POST form handling with data parsing
- Basic HTTP request routing
- Error handling and HTTP status codes

**Go Version:** 1.26.1

---

## Project Structure

```
GO-SERVER/
├── go.mod              # Go module definition
├── main.go             # Server implementation
└── static/
    ├── index.html      # Static homepage
    └── form.html       # Form page
```

---

## HTTP Routes

| Route | Method | Description |
|---|---|---|
| `/` | GET | Serves static files from `./static` directory |
| `/form` | POST | Processes form submission (name, address) |
| `/hello` | GET | Returns "Hello!" message |

---

## Code Documentation

### `main.go`

The server implements three route handlers:

**1. Static File Server**
```go
fileServer := http.FileServer(http.Dir("./static"))
http.Handle("/", fileServer)
```
Serves index.html and other static assets from the `static/` directory.

**2. Form Handler (POST)**
```go
func formHandler(w http.ResponseWriter, r *http.Request)
```
- Parses incoming form data
- Expects form fields: `name` and `address`
- Returns parsed values as response text

**3. Hello Handler (GET)**
```go
func helloHandler(w http.ResponseWriter, r *http.Request)
```
- Validates request path and method
- Returns "Hello!" for valid requests to `/hello`
- Returns 404 for invalid paths or non-GET requests

### `static/index.html`

A simple static HTML page with the title "Static website" served at the root path.

### `static/form.html`

An HTML form with two input fields:
- **Name** (text input)
- **Address** (text input)

The form POSTs to `/form` endpoint for processing.

---

## Running the Server

### Prerequisites
- Go 1.26.1 or later installed

### Start the Server

```bash
go run main.go
```

**Output:**
```
Starting server at port 8080
```

The server will be accessible at `http://localhost:8080`

### Build a Binary

```bash
go build -o GO-SERVER
./GO-SERVER
```

---

## Testing the Routes

1. **Homepage (Static Files)**
   ```
   http://localhost:8080/
   ```
   Opens the index.html page

2. **Form Page**
   ```
   http://localhost:8080/static/form.html
   ```
   Shows the form

3. **Form Submission**
   ```
   POST to http://localhost:8080/form
   ```
   Submit the form with name and address

4. **Hello Route**
   ```
   http://localhost:8080/hello
   ```
   Returns "Hello!"

---

## Key Dependencies

- **net/http** — Standard library HTTP server
- **fmt** — String formatting for output
- **log** — Logging for errors

No external dependencies required. Uses only Go standard library.
