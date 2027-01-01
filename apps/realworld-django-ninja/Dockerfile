FROM python:3.12-slim-bookworm

WORKDIR /app

RUN pip install --upgrade pip

COPY ./pyproject.toml .
RUN pip install .

COPY . .

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

CMD ["python3", "manage.py", "test", "apps"]
