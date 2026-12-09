FROM python:3.15-slim@sha256:61aca6f3a67d6b3f77996c9fc0e370163fa6402857657f6de7f014ec681a66e9

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY exporter.py .

RUN useradd --system --uid 10001 exporter \
    && chown -R exporter:exporter /app

USER exporter

CMD ["python", "-u", "exporter.py"]
