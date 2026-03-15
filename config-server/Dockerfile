# Stage 1: Build with Maven
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /project

COPY pom.xml .
COPY ./config-server/pom.xml ./config-server/
COPY ./config-server/src ./config-server/src

RUN mvn clean package -DskipTests -pl config-server -am

# Stage 2: Runtime
FROM eclipse-temurin:17-jre-jammy
WORKDIR /app

COPY --from=builder /project/config-server/target/*.jar app.jar

EXPOSE 8888
ENTRYPOINT ["sh", "-c", "java ${JAVA_OPTS} -jar /app.jar"]