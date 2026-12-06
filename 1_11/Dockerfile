# Make sure you have java 8 installed
# Build the project with ./mvnw package
# Run with java -jar ./target/docker-example-1.1.3.jar
# The project should open in 8080 and you get a message by pressing the button.

FROM amazoncorretto:8

# Unsure if this is correct as it isn't in the instructions, nor is it in java sprint project structure
WORKDIR /app

# Unsure if this is needed
COPY . .
# Again, unclear instructions, 
# COPY ./target/docker-example-1.1.3.jar .

RUN chmod +x mvnw && ./mvnw package

EXPOSE 8080

# It is unclear as what commands are needed, autosuggest says the following line
# but the lesson doesn't make this clear
CMD ["java", "-jar", "target/docker-example-1.1.3.jar"]
