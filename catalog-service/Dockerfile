FROM eclipse-temurin:17-jdk-jammy AS build

# Set the working directory
WORKDIR /app

# Copy the source code
COPY . /app

# Build the application
RUN ./mvnw clean package -DskipTests

# Use a smaller base image for the runtime
FROM eclipse-temurin:17-jre-jammy
# Set the working directory
WORKDIR /app
# Copy the built application from the build stage
COPY --from=build /app/target/catalog-service-0.0.1-SNAPSHOT.jar /app/catalog-service-0.0.1-SNAPSHOT.jar

# Expose the application port
EXPOSE 8083

# Run the application
ENTRYPOINT ["java", "-jar", "/app/catalog-service-0.0.1-SNAPSHOT.jar"]