FROM mysql:8.4

ENV MYSQL_TCP_PORT=3306 \
    LANG=C.UTF-8 \
    MYSQL_ROOT_PASSWORD=password

COPY init/ /docker-entrypoint-initdb.d/