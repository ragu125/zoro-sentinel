# ZORO SENTINEL — Backend Multi-Stage Production Dockerfile
FROM python:3.15-slim AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /build

COPY requirements.txt .
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --upgrade pip \
    && /opt/venv/bin/pip install -r requirements.txt "psycopg[binary]>=3.2.3" "redis>=5.2.0"

FROM python:3.15-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"

RUN groupadd --gid 10001 zoro \
    && useradd --uid 10001 --gid zoro --shell /usr/sbin/nologin --create-home zoro

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=zoro:zoro app ./app
COPY --chown=zoro:zoro alembic ./alembic
COPY --chown=zoro:zoro alembic.ini ./alembic.ini

# Controlled writable mount point for verified model artifacts (never copy private telemetry/keys).
RUN mkdir -p /app/ml_artifacts /app/ml_data && chown -R zoro:zoro /app/ml_artifacts /app/ml_data

USER zoro

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)" || exit 1

CMD ["sh", "-c", "alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 1"]
