Main.go
package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		switch r.URL.Path {
		case "/hello":
			fmt.Fprintf(w, "Hello, World!")
		case "/name":
			fmt.Fprintf(w, "viswa")
		case "/RegNumber":
			fmt.Fprintf(w, "47")
		case "/Department":
			fmt.Fprintf(w, "cyber sec")
		case "/Color":
			fmt.Fprintf(w, "Black")
		default:
			http.NotFound(w, r)
		}
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/hello\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}
Old docker 
# Use the official Golang image to create a build artifact
FROM golang:1.20 AS builder

# Set the Current Working Directory inside the container
WORKDIR /app

# Copy the entire source code into the container
COPY . .

# Build the Go app
RUN go build -o main .

# Start a new stage with a smaller image
FROM alpine:latest

# Copy the binary file from the builder stage
COPY --from=builder /app/main /app/main

# Expose the necessary port
EXPOSE 8080

# Run the binary file
CMD ["/app/main"]
Command 
go mod init example.com/myapp
go mod tidy
docker pull alpine:latest
docker build -t my-go-app .
Docker
1)docker pull nginx 
2)docker run -idt nginx
 3)docker ps
4)docker build. -t Docker_Username/filename
5)Rename the current Docker file as Dockerfile-old
6)Create a New docker file as Dockerfile
Paste the Following code in the Dockefile which you've Created

FROM golang:1.16-buster AS builder

Dockerfile 

RUN go build -o /hello_go_http
# Create a new release build stage
FROM gcr.io/distroless/base-debian10

# Set the working directory to the root directory path
WORKDIR /

# Copy over the binary built from the previous stage
COPY --from=builder /hello_go_http /hello_go_http

EXPOSE 8080

ENTRYPOINT ["/hello_go_http"]
1)docker pull nginx 
2)docker run -idt nginx
 3)docker ps
4)docker build. -t Docker_Username/filename