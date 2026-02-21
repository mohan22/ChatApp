# Spring Boot WebSocket Mini Project (Gradle)

A minimal chat application built with **Java 21** and **Spring Boot** using STOMP over WebSocket.

## Why Gradle (instead of Maven)
- **Faster incremental builds** with caching and daemon support.
- **Less XML boilerplate** and easier customization using Groovy/Kotlin DSL.
- Better fit when scaling from a mini project into a **multi-module** build.

## Prerequisites
- Java **21**
- Gradle **8.14+** installed locally

## Features
- WebSocket endpoint with SockJS fallback (`/ws-chat`)
- STOMP application destination (`/app/chat.send`)
- Topic broadcast destination (`/topic/messages`)
- Simple static browser client (`src/main/resources/static/index.html`)

## How to run
1. Verify Java version:
   ```bash
   java -version
   ```
2. Start the app:
   ```bash
   gradle bootRun
   ```
3. Open the app:
   - `http://localhost:8080`

## Run tests
```bash
gradle test
```

## Message Flow
1. Browser connects to `/ws-chat`.
2. Client sends message to `/app/chat.send`.
3. Controller broadcasts to `/topic/messages`.
4. All subscribed clients receive the message.
