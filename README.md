# Meine Nginx-Docker-Webseite

Kleine statische Demo (index.html, about.html) mit Nginx in Docker.
Build:
  docker build -t meine-webseite:1.2 .
Run:
  docker run -d --name meine-webseite -p 8080:80 meine-webseite:1.2

