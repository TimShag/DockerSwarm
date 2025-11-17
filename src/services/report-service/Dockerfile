# build
FROM  dquintela/openjdk-8-jdk-alpine:latest AS build

WORKDIR /app

COPY .mvn ./.mvn
COPY mvnw .
COPY pom.xml .
RUN ./mvnw dependency:go-offline

COPY src ./src
RUN ./mvnw package -DskipTests

#run
FROM amazoncorretto:8-alpine-jdk

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar
COPY wait-for-it.sh .
RUN apk add --no-cache bash && \
    chmod +x wait-for-it.sh
EXPOSE 8086

ENTRYPOINT ["./wait-for-it.sh", "postgres:5432", "-t", "60", "--", \
            "./wait-for-it.sh", "rabbit_mq:5672", "-t", "30", "--", \
            "java", "-jar", "app.jar"]

