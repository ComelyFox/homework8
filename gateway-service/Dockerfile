# Stage 1: Build
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /project

COPY pom.xml .
COPY ./gateway-service/pom.xml ./gateway-service/
COPY ./gateway-service/src ./gateway-service/src

RUN mvn clean package -DskipTests -pl gateway-service -am

# Stage 2: Runtime
FROM eclipse-temurin:21-jre-jammy
WORKDIR /app

COPY --from=builder /project/gateway-service/target/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["sh", "-c", "java ${JAVA_OPTS} -jar /app.jar"]