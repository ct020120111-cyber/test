FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    WEB_MODE=1 \
    PORT=8765 \
    ONLUYEN_DATA_DIR=/data \
    HEADLESS_BROWSER=1

RUN apt-get update && apt-get install -y --no-install-recommends \
    chromium \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

ENV CHROME_BIN=/usr/bin/chromium

WORKDIR /app
COPY app.py /app/app.py
COPY requirements.txt /app/requirements.txt

RUN mkdir -p /data

EXPOSE 8765
CMD ["python", "app.py"]
