FROM maven:3.9.11
EXPOSE 8080
WORKDIR /opt/server
COPY pom.xml .
COPY src .
RUN mvn clean package 
ENV CART_ENDPOINT=cart:8080 \
    DB_HOST=mysql
CMD ["/bin/java", "-jar", "/app/shipping.jar"]