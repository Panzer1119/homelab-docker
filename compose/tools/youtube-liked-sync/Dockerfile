FROM python:3.15-alpine@sha256:13776e2caf0d34b5e76aedb7cec8682d4912b694e2cfda15ec7391124c1d211b

RUN pip install --no-cache-dir \
    google-api-python-client==2.201.0 \
    google-auth-httplib2==0.4.4 \
    google-auth-oauthlib==1.5.0

WORKDIR /app

COPY scripts/sync_liked_videos.py /app/sync_liked_videos.py
COPY compose/tools/youtube-liked-sync/entrypoint.sh /app/entrypoint.sh

RUN chmod +x /app/entrypoint.sh

CMD ["/app/entrypoint.sh"]
