# Builds and runs the Hlala backend for Render. Multi-stage: the build stage
# has Maven and the JDK, the run stage only has the JRE, so the deployed image
# is small and has no build tooling in it.

FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /build

# Dependencies first, in their own layer, so an edit to application code does
# not force Maven to re-download the internet on every build.
COPY pom.xml .
RUN mvn -B dependency:go-offline

COPY src ./src
RUN mvn -B -DskipTests package

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Runs as its own unprivileged user, not root.
RUN addgroup -S hlala && adduser -S hlala -G hlala
COPY --from=build /build/target/hlala-backend-*.jar app.jar
USER hlala

# Render sets PORT and tells the container which port it proxies to; the app
# reads it via server.port in application.yml. MaxRAMPercentage keeps the JVM
# inside the small memory limit of Render's free instance type.
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75"
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
