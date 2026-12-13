FROM python:3.8-slim

WORKDIR /app

COPY . .

RUN apt-get update && apt-get install -y \
    build-essential \
    pkg-config \
    default-libmysqlclient-dev

RUN pip install flask mysqlclient

EXPOSE 5000

CMD ["python", "hello_flask/app.py"]