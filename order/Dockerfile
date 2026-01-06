FROM maven:3.8.6-amazoncorretto-17 AS builder
WORKDIR /build
COPY . /build
RUN mvn clean package -DskipTests -pl order -am

FROM amazoncorretto:17-alpine
WORKDIR /app
COPY --from=builder /build/order/target/order-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]