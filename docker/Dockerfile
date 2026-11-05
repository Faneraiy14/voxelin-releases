# Сервер Voxelin у Docker - бере готову збірку за публічним списком версій (як у Mojang):
#   https://flhub.luchezarikcentr.com/voxelin/versions.json
# Зібрати будь-де, без вихідного коду:
#   docker build -t voxelin-server https://github.com/Faneraiy14/voxelin-releases.git#main:docker
#   docker build --build-arg VERSION=1.3.1 -t voxelin-server:1.3.1   # на хостингу - завжди з версією https://github.com/Faneraiy14/voxelin-releases.git#main:docker
# Запуск: docker run -dit --name voxelin -p 24555:24555 -v voxelin-data:/data voxelin-server [--world Острів --survival ...]
# Код запрошення: docker logs voxelin · консоль: docker attach voxelin (вийти, не зупиняючи, - Ctrl+P Ctrl+Q) · docker stop voxelin - світ зберігається.
FROM alpine:3.20 AS fetch
ARG VERSION=latest
ARG MANIFEST=https://flhub.luchezarikcentr.com/voxelin/versions.json
RUN apk add --no-cache curl jq unzip
RUN set -e; \
    curl -fsSL "$MANIFEST" -o /m.json; \
    V="$VERSION"; [ "$V" = latest ] && V=$(jq -r '.latest.server' /m.json); \
    E=$(jq -c --arg v "$V" '.versions[] | select(.id == $v)' /m.json); \
    [ -n "$E" ] || { echo "немає версії $V у списку"; exit 1; }; \
    [ "$(echo "$E" | jq -r '.server')" != null ] || { echo "у версії $V ще немає сервера без вікна (є з 1.2.0)"; exit 1; }; \
    curl -fsSL "$(echo "$E" | jq -r '.download.url')" -o /v.zip; \
    echo "$(echo "$E" | jq -r '.download.sha256')  /v.zip" | sha256sum -c -; \
    unzip -q /v.zip -d /x; mv "/x/$(echo "$E" | jq -r '.download.dir')" /opt/voxelin; \
    rm -f /opt/voxelin/lib/*natives-windows*.jar; \
    echo "$E" | jq -r '.server.mainClass' > /opt/voxelin/MAIN; echo "$V" > /opt/voxelin/VERSION

FROM eclipse-temurin:21-jre
COPY --from=fetch /opt/voxelin /opt/voxelin
WORKDIR /data
VOLUME /data
EXPOSE 24555
STOPSIGNAL SIGTERM
ENV JAVA_OPTS="-Xmx2G"
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -Djava.awt.headless=true -Dfile.encoding=UTF-8 -cp '/opt/voxelin/out:/opt/voxelin/lib/*' $(cat /opt/voxelin/MAIN) \"$@\"", "voxelin"]
