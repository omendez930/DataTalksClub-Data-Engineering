# Start with slim Python 3.13 image
FROM python:3.13.11-slim

# Copy uv binary from official uv image (multi-stage build pattern)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /code

ENV PATH="/code/.venv/bin:$PATH"

COPY pyproject.toml .python-version uv.lock README.md ./

COPY src/ ./src/

COPY ingest_data.py .

RUN uv sync --locked




ENTRYPOINT [ "python", "ingest_data.py" ]