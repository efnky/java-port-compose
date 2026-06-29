# java-port-compose

Bölüm 4 — port tespiti (docker-compose.yml).

Spring Boot, kaynakta port YOK, .env YOK. `docker-compose.yml` → `ports: 8084:8084` + `environment: SERVER_PORT=8084`. Dockerfile YOK.

Beklenen: komuta portu compose'tan (8084) çıkarır (kaynak=COMPOSE) ve compose environment'ı enjekte eder → uygulama 8084'te dinler. Endpoint: `java-port-compose (port from docker-compose.yml, actual=8084)`.
