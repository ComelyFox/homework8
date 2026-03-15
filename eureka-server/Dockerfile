# Stage 1: Build
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /project

COPY pom.xml .
COPY ./eureka-server/pom.xml ./eureka-server/
COPY ./eureka-server/src ./eureka-server/src

RUN mvn clean package -DskipTests -pl eureka-server -am

# Stage 2: Runtime
FROM eclipse-temurin:17-jre-jammy
WORKDIR /app

COPY --from=builder /project/eureka-server/target/*.jar app.jar

EXPOSE 8761
ENTRYPOINT ["sh", "-c", "java ${JAVA_OPTS} -jar /app.jar"]