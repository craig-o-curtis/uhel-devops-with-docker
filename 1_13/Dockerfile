
# golang
FROM golang:1.16

WORKDIR /app

# port 8080

# golang:latest

COPY . .

# RUN go mod download
# RUN go mod tidy

# Need envvars PORT 8080, REQUEST_ORIGIN, REDIS_HOST port 6379
# POSTGRES_HOST, port 5432
# POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DATABASE

# ENV
ENV PORT=8080
ENV REQUEST_ORIGIN=http://localhost:8080
# ENV REDIS_HOST=localhost
# ENV POSTGRES_HOST=localhost
# ENV POSTGRES_USER=postgres
# ENV POSTGRES_PASSWORD=postgres
# ENV POSTGRES_DATABASE=postgres

EXPOSE 8080

RUN go build 
RUN go test ./...

CMD ["./server"]