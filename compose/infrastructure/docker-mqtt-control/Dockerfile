FROM python:3.15-alpine@sha256:5958ff510401d845cd39ae2c4a56503425026b4a9b344d86df5454918adbee79

RUN pip install --no-cache-dir \
    paho-mqtt==2.1.0 \
    docker==7.1.0

WORKDIR /app

COPY controller.py .

CMD ["python", "-u", "controller.py"]
