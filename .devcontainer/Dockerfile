FROM debian:bookworm-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    bash git curl wget unzip tzdata openssl ca-certificates \
    && rm -rf /var/lib/apt/lists/*


COPY install.sh ./install.sh
COPY start.sh   ./start.sh
COPY config.json /etc/config.json


RUN chmod +x ./install.sh ./start.sh && ./install.sh


CMD ["/app/start.sh"]
