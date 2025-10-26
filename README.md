\# Simple Flask Web App with Docker



This project demonstrates a Python Flask web app containerized using Docker and deployed on Amazon Linux.



\## Run Instructions

1\. Build Docker image: `docker build -t myflaskapp .`

2\. Run container: `docker run -d -p 80:5000 myflaskapp`

3\. Visit: `http://<EC2-PUBLIC-IP>`



