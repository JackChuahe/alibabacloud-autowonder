# syntax=docker/dockerfile:1
ARG AUTOWONDER_RUNTIME_IMAGE=eclipse-temurin:21-jre-jammy@sha256:468586c92d39f8cbad76574623db3fe001625ed4d895431c3ff7bd2ec9ce7ae3
FROM --platform=$BUILDPLATFORM maven:3.9.9-eclipse-temurin-21 AS build

WORKDIR /workspace
COPY pom.xml VERSION ./
COPY frontend ./frontend
COPY src ./src
COPY docs ./docs
COPY scripts ./scripts
COPY APP-META ./APP-META
RUN --mount=type=cache,target=/root/.m2 \
    --mount=type=cache,target=/root/.cache/auto-wonder/npm \
    mvn -DskipGitCommitId=true package

FROM ${AUTOWONDER_RUNTIME_IMAGE}

RUN groupadd --system autowonder && \
    useradd --system --gid autowonder --home /app autowonder && \
    install -d -o autowonder -g autowonder /app/logs

WORKDIR /app
COPY --from=build /workspace/target/auto-wonder.jar /app/auto-wonder.jar

USER autowonder
EXPOSE 7001

ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/auto-wonder.jar"]
