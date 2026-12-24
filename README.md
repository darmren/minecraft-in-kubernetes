# minecraft-in-kubernetes

![Minecraft](https://img.shields.io/badge/Minecraft-26.3-62B47A)
![Paper](https://img.shields.io/badge/Paper-26.3-444444)
![Velocity](https://img.shields.io/badge/Velocity-4.4.1-1BBAE1)
![Helm](https://img.shields.io/badge/Helm-3-0F1689?logo=helm)
![Kubernetes](https://img.shields.io/badge/k3s-v1.37-FFC61C?logo=k3s)

Helm chart для развёртывания игровой платформы Minecraft Java Edition 26.3 в Kubernetes.

Платформа включает два независимых игровых мира (Survival и Creative) и прокси-сервер Velocity, который обеспечивает единую точку подключения и переключение между мирами без выхода из игры. Игровые данные хранятся на постоянных томах, состояние серверов отслеживается в Prometheus и Grafana.

## Возможности

- **Единая точка подключения.** Velocity принимает все соединения и распределяет игроков по мирам. Переключение между мирами выполняется командой `/server`.
- **Изоляция миров.** Каждый мир работает в отдельном StatefulSet с собственным Pod и PersistentVolumeClaim. Остановка или сбой одного мира не влияет на другой.
- **Сохранность данных.** Данные миров сохраняются при удалении Pod, обновлении и повторной установке release.
- **Автоматическое восстановление.** Для всех компонентов настроены startup, readiness и liveness пробы. Повреждённые и удалённые Pod восстанавливаются контроллерами Kubernetes.
- **Сетевая изоляция.** Внешний доступ открыт только к прокси. Доступ к игровым серверам ограничен NetworkPolicy.
- **Мониторинг.** По каждому миру собираются доступность, число игроков, TPS, MSPT, потребление CPU и памяти, количество перезапусков.
- **Расширяемость.** Новый мир добавляется одной записью в `values.yaml`, необходимые ресурсы Kubernetes создаются автоматически.

## Архитектура

```
игрок ─► velocity-service :25565 ─► velocity
                                      ├─► survival-0 ── PVC data-survival-0
                                      └─► creative-0 ── PVC data-creative-0

Prometheus ─► PodMonitor ─► :9101/metrics (TickScope) ─► Grafana
```

| Компонент | Ресурсы Kubernetes | Назначение |
|---|---|---|
| Velocity | Deployment, Service (LoadBalancer) | точка входа и маршрутизация игроков |
| Игровые миры | StatefulSet, headless Service, PVC | игровые серверы Paper |
| Конфигурация | ConfigMap | настройки Velocity, Paper и экспортёра метрик |
| Ключ forwarding | Secret | общий секрет прокси и игровых серверов |
| Сетевые политики | NetworkPolicy | ограничение входящего трафика к мирам |
| Мониторинг | PodMonitor | сбор метрик игровых серверов |

Используемые компоненты:

- игровые серверы — Paper 26.3 на образе [itzg/minecraft-server](https://github.com/itzg/docker-minecraft-server);
- прокси — Velocity на образе [itzg/mc-proxy](https://github.com/itzg/docker-mc-proxy) в режиме modern forwarding;
- игровые метрики — плагин [TickScope](https://github.com/gzimbric/TickScope);
- метрики кластера — cAdvisor и kube-state-metrics из [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack).

## Требования

- Kubernetes с поддержкой NetworkPolicy и Service типа LoadBalancer. Проверено на k3s v1.37 со встроенными контроллером сетевых политик и ServiceLB.
- StorageClass по умолчанию (в k3s это `local-path`).
- Helm 3.
- Не менее 6 ГБ свободной оперативной памяти для игровых серверов и прокси, без учёта мониторинга.
- Доступ Pod в интернет: при первом запуске загружаются Paper и плагины.

## Установка

### 1. Создание Secret

Ключ forwarding создаётся до установки chart и в репозитории не хранится:

```bash
kubectl create namespace minecraft
kubectl create secret generic velocity-secret -n minecraft \
    --from-literal=forwarding.secret="$(openssl rand -hex 32)"
```

### 2. Установка chart

```bash
git clone https://github.com/<username>/minecraft-k8s.git
cd minecraft-k8s

helm lint .
helm install mc . -n minecraft
kubectl get pods -n minecraft -w
```

Первый запуск игровых серверов занимает 1–2 минуты. Установка завершена, когда все Pod находятся в состоянии `1/1 Running`.

### 3. Подключение

Внешний адрес прокси:

```bash
kubectl get svc velocity-service -n minecraft
```

Для подключения укажите в клиенте Minecraft 26.3 адрес `EXTERNAL-IP:25565`. Переключение между мирами:

```
/server survival
/server creative
```

## Конфигурация

Параметры развёртывания задаются в `values.yaml` или через `--set`. Изменять шаблоны для этого не требуется.

```yaml
common:
  version: "26.3"
  port: 25565
  image: itzg/minecraft-server:java25
  java:
    heap: 1536M
  volume:
    size: 2Gi
  resources:
    requests: { cpu: 500m, memory: 2048Mi }
    limits:   { cpu: 1,    memory: 2560Mi }
  velocity:
    image: itzg/mc-proxy:java25
    replicas: 1
    heap: 512M
    try: ["survival"]
    resources:
      requests: { cpu: 100m, memory: 768Mi }
      limits:   { cpu: 500m, memory: 1Gi }

worlds:
  survival:
    mode: survival
    replicas: 1
  creative:
    mode: creative
    replicas: 1

monitoring:
  enabled: true
  interval: 15s
```

| Параметр | Описание |
|---|---|
| `common.version` | версия Minecraft и Paper |
| `common.port` | игровой порт серверов и прокси |
| `common.image` | образ игрового сервера |
| `common.java.heap` | размер heap JVM игрового сервера |
| `common.volume.size` | размер тома игрового мира |
| `common.resources` | запросы и лимиты ресурсов игрового сервера |
| `common.velocity.image` | образ прокси |
| `common.velocity.replicas` | количество реплик прокси |
| `common.velocity.heap` | размер heap JVM прокси |
| `common.velocity.try` | мир, в который игрок попадает при подключении |
| `common.velocity.resources` | запросы и лимиты ресурсов прокси |
| `worlds.<name>.mode` | режим игры (`survival`, `creative`, `adventure`) |
| `worlds.<name>.replicas` | `1` — мир запущен, `0` — мир остановлен |
| `monitoring.enabled` | создание PodMonitor |
| `monitoring.interval` | интервал сбора метрик |

### Добавление мира

Добавьте запись в раздел `worlds` и обновите release:

```yaml
worlds:
  adventure:
    mode: adventure
    replicas: 1
```

```bash
helm upgrade mc . -n minecraft
```

Для нового мира будут созданы StatefulSet, Service, NetworkPolicy и PodMonitor, а сам мир будет добавлен в конфигурацию Velocity.

### Остановка мира

```bash
helm upgrade mc . -n minecraft --set worlds.creative.replicas=0
```

Игроки остановленного мира автоматически перенаправляются в доступный мир. Для запуска установите `replicas=1`, данные мира при этом сохраняются.

## Ресурсы и пробы

| Компонент | Requests | Limits | Пробы |
|---|---|---|---|
| Игровой сервер | 500m CPU, 2048Mi | 1 CPU, 2560Mi | `mc-health` |
| Velocity | 100m CPU, 768Mi | 500m CPU, 1Gi | `tcpSocket` |

- Лимит памяти игрового сервера оставляет около 1 ГБ сверх heap для памяти вне heap: метаданных классов, потоков и сетевых буферов.
- Velocity не обрабатывает игровой мир, а только пересылает пакеты, поэтому ему выделено существенно меньше ресурсов.
- `startupProbe` игрового сервера допускает до 10 минут на первый запуск, чтобы liveness-проба не перезапускала сервер во время загрузки.
- Deployment Velocity содержит аннотацию `checksum/config`: при изменении конфигурации прокси Pod пересоздаётся автоматически.

## Мониторинг

Chart создаёт PodMonitor для каждого мира. Для их обработки требуется Prometheus Operator, например из kube-prometheus-stack:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack \
    -n monitoring --create-namespace -f monitoring/monitoring-values.yaml
```

Файл `monitoring/monitoring-values.yaml` содержит параметр `podMonitorSelectorNilUsesHelmValues: false`, поэтому Prometheus обрабатывает PodMonitor без метки `release`. Также в нём ограничено потребление ресурсов компонентами мониторинга.

Дашборд Grafana находится в `monitoring/dashboard.json` и импортируется через Dashboards → New → Import. Доступ к Grafana:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

| Показатель | Источник | PromQL |
|---|---|---|
| Доступность | Prometheus | `up{namespace="minecraft"}` |
| Количество игроков | TickScope | `mc_players_online` |
| TPS | TickScope | `mc_tps` |
| MSPT, мс | TickScope | `mc_tick_duration_seconds{statistic="avg"} * 1000` |
| CPU | cAdvisor | `rate(container_cpu_usage_seconds_total{namespace="minecraft"}[1m])` |
| Память | cAdvisor | `container_memory_working_set_bytes{namespace="minecraft"}` |
| Перезапуски | kube-state-metrics | `kube_pod_container_status_restarts_total{namespace="minecraft"}` |

PodMonitor выбирает Pod по метке `app`, поэтому после пересоздания Pod сбор метрик возобновляется автоматически.

## Хранение данных

PVC создаются через `volumeClaimTemplates` и не входят в состав release. Поэтому `helm upgrade` и `helm uninstall` их не удаляют, а при повторной установке StatefulSet подключает существующие PVC по имени.

Перед обслуживанием рекомендуется принудительно сохранить миры:

```bash
kubectl exec -n minecraft survival-0 -- rcon-cli save-all
kubectl exec -n minecraft creative-0 -- rcon-cli save-all
```

> [!WARNING]
> Удаление PVC или namespace `minecraft` приводит к безвозвратной потере игровых миров: StorageClass `local-path` использует политику `reclaimPolicy: Delete`.

## Безопасность

- Ключ forwarding хранится только в Secret и передаётся игровым серверам через переменную окружения. ConfigMap содержит только ссылку `${CFG_VELOCITY_SECRET}`.
- У игровых серверов headless Service без внешних адресов.
- NetworkPolicy разрешает доступ к игровому порту только для Pod с меткой `app=velocity`, а к порту метрик — только из namespace `monitoring`.
- По умолчанию параметр `online-mode` отключён. Для публичного сервера его необходимо включить на стороне Velocity.

## Структура репозитория

```
.
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── statefulset.yaml
│   ├── service.yaml
│   ├── networkpolicy.yaml
│   ├── podmonitor.yaml
│   ├── paper-global-configmap.yaml
│   ├── tickscope-configmap.yaml
│   ├── velocity-configmap.yaml
│   ├── velocity-deployment.yaml
│   └── velocity-service.yaml
└── monitoring/
    ├── monitoring-values.yaml
    └── dashboard.json
```

## Удаление

```bash
helm uninstall mc -n minecraft            # игровые данные сохраняются
kubectl delete pvc -n minecraft --all     # безвозвратное удаление миров
```
