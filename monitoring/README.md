# Мониторинг VM (ПР № 14)

Prometheus, Grafana, Node Exporter и cAdvisor в Docker Compose на учебной VM `devops-vm`.
Все службы работают в `network_mode: host` и слушают только `127.0.0.1` VM.

| Файл | Назначение |
|---|---|
| `compose.yml` | 4 службы мониторинга + учебный контейнер `monitoring-demo` (0,5 CPU, 128 МиБ, без сети) |
| `prometheus.yml` | опрос `prometheus` (:9090), `node` (:9100), `cadvisor` (:18080) каждые 15 с; хранение 7 сут / 1 ГБ |
| `datasources.yml` | provisioning источника Prometheus в Grafana (uid `prometheus-lab`) |
| `dashboard.json` | экспорт дашборда «DevOps VM — Сальников» (Classic JSON): VM CPU, VM RAM, Container CPU, Container RAM, Targets |

## Запуск

На VM:

```bash
mkdir -p ~/monitoring && cd ~/monitoring
# скопировать compose.yml, prometheus.yml, datasources.yml
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
sudo ss -tlnp | grep -E ':(3000|9090|9100|18080)\b'   # только 127.0.0.1
```

На управляющем узле — SSH-туннель (терминал оставить открытым):

```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@<IP-VM>
```

Prometheus — http://127.0.0.1:9090, Grafana — http://127.0.0.1:3000 (при первом входе `admin`/`admin`
и обязательная смена пароля; пароль в Git не хранится). Дашборд: Dashboards → New → Import → `dashboard.json`.

Остановка без потери данных — `sudo docker compose down` (тома `prometheus-data` и `grafana-data` сохраняются;
`down -v` удалит их). Содержимое томов, пароли и секреты в репозиторий не копируются.

Замечание: встроенный healthcheck образа cAdvisor обращается к `localhost:<port>`, а `localhost` в контейнере
разрешается в `::1`; так как cAdvisor слушает только `127.0.0.1`, контейнер помечается `unhealthy`,
хотя `/healthz` на 127.0.0.1:18080 отвечает `ok` и сбор метрик работает.
