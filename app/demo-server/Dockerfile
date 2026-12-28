# Runtime image for demo-server.
#
# The CI pipeline builds the jar on the runner (./gradlew build) BEFORE running
# `docker build`, so this image only packages the pre-built Spring Boot fat jar.
# Build locally with:  ./gradlew build && docker build -t demo-server .
FROM eclipse-temurin:21-jre

WORKDIR /app

# Spring Boot produces <name>-<version>.jar (executable) and <name>-<version>-plain.jar.
COPY build/libs/ /tmp/libs/
RUN set -eux; \
    JAR="$(find /tmp/libs -maxdepth 1 -name '*.jar' ! -name '*-plain.jar' | head -n1)"; \
    test -n "${JAR}"; \
    mv "${JAR}" /app/app.jar; \
    rm -rf /tmp/libs; \
    useradd --system --uid 10001 --no-create-home app

USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
