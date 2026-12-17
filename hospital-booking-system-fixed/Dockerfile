# ============================================================
# Hospital Booking System - production image (Render / Docker)
# ============================================================

# ---------- Build stage ----------
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /build

# Cache dependencies in their own layer
COPY pom.xml .
RUN mvn -B -q dependency:go-offline

COPY src ./src
RUN mvn -B -q clean package -DskipTests

# ---------- Runtime stage ----------
FROM eclipse-temurin:17-jre-alpine
RUN addgroup -S app && adduser -S -G app app
WORKDIR /app

COPY --from=build /build/target/*.jar app.jar
RUN chown -R app:app /app
USER app

# Tuned for Render's free 512 MB instance (usage: 512 MB RAM / 0.1 CPU)
ENV JAVA_OPTS="-XX:MaxRAMPercentage=62 -XX:MaxMetaspaceSize=112m -XX:+UseSerialGC -Djava.awt.headless=true"

EXPOSE 8080
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]
