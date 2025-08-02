# Use an official JDK image
FROM openjdk:17-jdk-slim

# Set the working directory
WORKDIR /app

# Copy Maven-built JAR (build using mvn clean install first)
COPY target/banking-1.0.0.jar app.jar

# Expose port
EXPOSE 8080

# Run the app
ENTRYPOINT ["java", "-jar", "app.jar"]
