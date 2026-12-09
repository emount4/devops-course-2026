# Практическая работа №14 — мониторинг VM

Docker Compose запускает Prometheus, Grafana, Node Exporter, cAdvisor и тестовый контейнер monitoring-demo.

## Запуск

На VM из каталога monitoring:

```sh
sudo docker compose up -d
sudo docker compose ps
```

Откройте Grafana через SSH-туннель и импортируйте dashboard.json с источником Prometheus. Источник данных создаётся из datasources.yml при запуске Grafana.

## Остановка

```sh
sudo docker compose down
```

Именованные тома сохраняют дашборд Grafana и историю Prometheus при пересоздании контейнеров.
