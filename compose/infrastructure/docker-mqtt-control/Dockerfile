FROM python:3.15-alpine@sha256:bbd1ee7fbacaa4773bb3043ab007801c98685f4b0098083e75e85b5a155e49cb

RUN pip install --no-cache-dir \
    paho-mqtt==2.1.0 \
    docker==7.1.0

WORKDIR /app

COPY controller.py .

CMD ["python", "-u", "controller.py"]
