# Docker
Learn and Build Docker for microservices
This is the single most important Docker skill for interviews. The idea: use multiple FROM statements in one Dockerfile. Early stages build your app, the final stage contains only what's needed to run it.
Without multi-stage your SpringBoot image might be 600–800MB (includes JDK, Maven, all build tools). With multi-stage it drops to 80–150MB.

# Multi-stage Dockerfiles
# Backend sample Dockerfile
# Stage 1 — Build stage (uses full JDK + Maven)
FROM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline        
# download deps first — cached separately
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2 — Runtime stage (only JRE, no Maven, no source)
FROM eclipse-temurin:21-jre-alpine AS runtime
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
COPY --from=builder /app/target/*.jar app.jar
USER appuser
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
