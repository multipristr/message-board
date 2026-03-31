# syntax=docker/dockerfile:experimental
FROM eclipse-temurin:8u482-b08-jdk-jammy AS build
WORKDIR /home/gradle/src

COPY . /home/gradle/src
RUN chmod +x gradlew
RUN --mount=type=cache,target=/root/.gradle ./gradlew clean build --no-watch-fs --no-daemon --no-build-cache --refresh-dependencies --no-configuration-cache

FROM eclipse-temurin:8u482-b08-jre-jammy

EXPOSE 8080

# Mandatory on Ubuntu/Jammy in 512MB containers to stop glibc native memory bloat
ENV MALLOC_ARENA_MAX=2

RUN mkdir /app

COPY --from=build /home/gradle/src/build/libs/*.jar /app/message-board-backend.jar
ENTRYPOINT ["java", "-Xms96m", "-Xmx180m", "-XX:MaxMetaspaceSize=115m", "-XX:ReservedCodeCacheSize=32m", "-XX:MaxDirectMemorySize=32m", "-XX:TieredStopAtLevel=1", "-Xss256k", "-XX:+UseSerialGC", "-Dspringdoc.packages-to-scan=org.controller", "-jar", "/app/message-board-backend.jar"]
