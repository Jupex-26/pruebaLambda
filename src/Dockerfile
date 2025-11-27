FROM openjdk:23-ea-1-jdk as build

WORKDIR /usr/src/app
COPY . .
RUN javac Main.java && jar cfm app.jar META-INF/MANIFEST.MF Main.class
FROM eclipse-temurin:23-jre-alpine
WORKDIR /usr/src/app
COPY --from=build /usr/src/app/app.jar /usr/src/app/app.jar
CMD ["java","-jar","app.jar"]