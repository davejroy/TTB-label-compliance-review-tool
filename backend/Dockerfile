# syntax=docker/dockerfile:1
FROM python:3.15.3-slim-trixie AS base

# Prevent Python from writing .pyc files and enable unbuffered output
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=8000

# Install minimal OS dependencies for Pillow and OpenCV headless.
# Upgrade first so Debian security patches (openssl, perl, etc.) land.
# Debian 13 (trixie) renamed libglib2.0-0 to libglib2.0-0t64 (64-bit time_t).
RUN apt-get update && apt-get upgrade -y --no-install-recommends \
    && apt-get install -y --no-install-recommends \
    libglib2.0-0t64 \
    libgl1 \
    libheif1 \
    libde265-0 \
    && rm -rf /var/lib/apt/lists/*

# Create non-root system user and group
RUN groupadd -r appgroup && useradd -r -g appgroup -d /home/appuser -m -s /bin/bash appuser

WORKDIR /app

# Copy requirements and install via pip. Drop pip/setuptools/wheel afterwards
# so leftover packaging tools (and their CVEs) are not in the runtime image.
COPY backend/requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r /app/requirements.txt \
    && pip uninstall -y pip setuptools wheel

# Copy application source code
COPY backend/app /app/app

# Set ownership to non-root user
RUN chown -R appuser:appgroup /app

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=15s --timeout=5s --start-period=10s --retries=3 \
    CMD python3 -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/api/health', timeout=5)" || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
