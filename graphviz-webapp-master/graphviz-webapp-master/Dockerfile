
# ==========================================
# Stage 1: Build Application
# ==========================================
FROM maven:3.9.9-eclipse-temurin-8 AS build

WORKDIR /app

# Clone Graphviz Web Application
RUN git clone https://github.com/omerio/graphviz-webapp.git .

# Build WAR
RUN mvn clean package -DskipTests


# ==========================================
# Stage 2: Jetty Runtime
# ==========================================
FROM jetty:9.4-jre8

USER root

# Install Graphviz
RUN apt-get update \
    && apt-get install -y --no-install-recommends graphviz \
    && rm -rf /var/lib/apt/lists/*

# Deploy WAR
COPY --from=build /app/target/graphviz-webapp.war \
    /var/lib/jetty/webapps/ROOT.war

# Logging configuration
COPY logging.ini /var/lib/jetty/start.d/

# Render configuration
ENV PORT=10000

EXPOSE 10000

# Start Jetty
CMD ["sh", "-c", "java -jar $JETTY_HOME/start.jar jetty.http.port=${PORT:-10000}"]
