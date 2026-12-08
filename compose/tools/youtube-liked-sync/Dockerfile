FROM python:3.15-alpine@sha256:5958ff510401d845cd39ae2c4a56503425026b4a9b344d86df5454918adbee79

RUN pip install --no-cache-dir \
    google-api-python-client==2.201.0 \
    google-auth-httplib2==0.4.4 \
    google-auth-oauthlib==1.5.0

WORKDIR /app

COPY scripts/sync_liked_videos.py /app/sync_liked_videos.py
COPY compose/tools/youtube-liked-sync/entrypoint.sh /app/entrypoint.sh

RUN chmod +x /app/entrypoint.sh

CMD ["/app/entrypoint.sh"]
