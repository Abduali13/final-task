FROM eclipse-temurin:17-jre
WORKDIR /app
RUN groupadd -r spring && useradd -r -g spring spring
USER spring:spring
COPY target/report-service-*.jar app.jar
ENV SPRING_PROFILES_ACTIVE=disabled-integrations
ENV DB_ENABLED=false
ENV QUEUE_ENABLED=false
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]