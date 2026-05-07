FROM eclipse-temurin:11-jre-alpine

ENV TRACCAR_VERSION 5.8

WORKDIR /opt/traccar

RUN set -ex && \
    apk add --no-cache mysql-client

COPY conf/tracker-server.jar /opt/traccar
COPY conf/default.xml /opt/traccar
COPY conf/traccar.xml /opt/traccar/conf/traccar.xml
COPY conf/lib /opt/traccar/lib
COPY conf/schema /opt/traccar/schema

ENTRYPOINT ["java", "-Xms1g", "-Xmx1g", "-Djava.net.preferIPv4Stack=true"]

CMD ["-jar", "tracker-server.jar", "conf/traccar.xml"]

EXPOSE 3002/tcp
EXPOSE 5004/tcp
EXPOSE 5011/tcp
EXPOSE 5013/tcp
EXPOSE 5023/tcp
EXPOSE 5027/tcp
EXPOSE 5033/tcp
EXPOSE 5046/tcp
EXPOSE 5055/tcp
EXPOSE 5082/udp
EXPOSE 5094/tcp
EXPOSE 5154/tcp