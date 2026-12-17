FROM maven:3.10.3 AS maven

FROM eclipse-temurin:25.0.5.1_2-jdk-noble

# Base tools come from the tools image (see images/tools/Dockerfile)
RUN --mount=type=bind,source=bricks,target=/tmp/bricks \
    --mount=type=bind,from=tools,source=/,target=/tools \
    bash -x /tmp/bricks/install-base-tools.sh && \
    bash -x /tmp/bricks/install-sonarqube-tools.sh && \
    bash -x /tmp/bricks/install-docker-tools.sh

# Maven from the official image (apt only ships 3.8.x on noble)
COPY --from=maven /usr/share/maven /opt/maven
RUN ln -sf /opt/maven/bin/mvn /usr/local/bin/mvn
ENV MAVEN_HOME=/opt/maven
