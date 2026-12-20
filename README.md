# Моніторинг мережі на базі Prometheus і Grafana

Дікусар Павло Сергійович, 243 навчальна група.

## Що це і як працює

- **windows_exporter** збирає метрики комп'ютера (CPU, пам'ять, диски, мережеві адаптери) і віддає їх на `http://localhost:9182/metrics`.
- **Prometheus** кожні 5 секунд забирає метрики й зберігає їх у своїй базі. Адреса: `http://localhost:9090`.
- **Grafana** бере дані з Prometheus і малює графіки. Адреса: `http://localhost:3000`.

Схема: `windows_exporter (9182)` → `Prometheus (9090)` → `Grafana (3000)`.

Версії: Prometheus 3.17.0, windows_exporter 0.32.2, Grafana 13.4.0 (Windows, amd64).

## 1. Підготовка

Створіть папку `C:\monitoring` і завантажте в неї три програми:

| Програма | Звідки |
|---|---|
| Prometheus (`prometheus-3.17.0.windows-amd64.zip`) | github.com/prometheus/prometheus/releases |
| windows_exporter (`windows_exporter-0.32.2-amd64.exe`) | github.com/prometheus-community/windows_exporter/releases |
| Grafana OSS (`grafana-13.4.0.windows-amd64.zip`) | grafana.com/grafana/download?platform=windows |

Розпакуйте обидва zip-архіви в `C:\monitoring`. Перевірити файли можна командою `Get-FileHash`, суми є на сторінках завантаження.

## 2. Налаштування Prometheus

У папці Prometheus відкрийте `prometheus.yml` і замініть вміст на:

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']

  - job_name: windows
    static_configs:
      - targets: ['localhost:9182']

  - job_name: grafana
    static_configs:
      - targets: ['localhost:3000']
```

Тут три «цілі» (targets): сам Prometheus, комп'ютер (через windows_exporter) і Grafana.

## 3. Запуск

Відкрийте три вікна PowerShell і запустіть по одній програмі. Шляхи підставте свої.

```powershell
C:\monitoring\windows_exporter-0.32.2-amd64.exe --web.listen-address=:9182 --collectors.enabled=cpu,memory,logical_disk,net,os
```

```powershell
cd C:\monitoring\prometheus-3.17.0.windows-amd64
.\prometheus.exe --config.file=prometheus.yml
```

```powershell
cd C:\monitoring\grafana-13.4.0\bin
.\grafana.exe server
```

## 4. Перевірка Prometheus

Відкрийте `http://localhost:9090/targets`. Усі три цілі мають стан **UP**.

![Цілі Prometheus](01-prometheus-targets.jpg)

*Рис. 1. Prometheus Targets: grafana, prometheus, windows у стані UP*

Відкрийте вкладку **Query**, введіть запит і натисніть **Execute**, потім виберіть **Graph**. Запит нижче показує, скільки байтів за секунду приймають усі мережеві адаптери:

```
sum(rate(windows_net_bytes_received_total[1m]))
```

![Графік у Prometheus](02-prometheus-graph.jpg)

*Рис. 2. Запит у Prometheus: вхідний мережевий трафік*

## 5. Вхід у Grafana

Відкрийте `http://localhost:3000`. Під час першого входу логін і пароль: `admin` / `admin`, далі Grafana попросить змінити пароль.

![Вхід у Grafana](03-grafana-login.jpg)

*Рис. 3. Сторінка входу в Grafana*

![Головна Grafana](04-grafana-home.jpg)

*Рис. 4. Головна сторінка Grafana після входу*

## 6. Підключення Prometheus до Grafana

Меню **Connections → Data sources → Add data source**, виберіть **Prometheus**.

![Вибір джерела даних](05-grafana-add-datasource.jpg)

*Рис. 5. Додавання джерела даних: вибір Prometheus*

У полі **Prometheus server URL** введіть `http://localhost:9090`.

![Адреса Prometheus](06-grafana-datasource-url.jpg)

*Рис. 6. Адреса сервера Prometheus*

Прокрутіть вниз і натисніть **Save & test**. Повідомлення «Successfully queried the Prometheus API» означає, що зв'язок працює.

![Перевірка джерела](07-grafana-datasource-ok.jpg)

*Рис. 7. Save & test: Prometheus API відповідає*

## 7. Дашборд

Готовий дашборд лежить у файлі `dashboard.json` (6 панелей: CPU, пам'ять, мережа прийнято, мережа відправлено, вільне місце на дисках, стан цілей).

Меню **Dashboards → New → Import**. Вставте вміст `dashboard.json` у поле **Import via dashboard JSON model** і натисніть **Load**.

![Імпорт JSON](08-grafana-import-json.jpg)

*Рис. 8. Імпорт дашборда: JSON вставлено*

Перевірте назву й натисніть **Import**.

![Параметри імпорту](09-grafana-import-options.jpg)

*Рис. 9. Параметри імпорту дашборда*

Якщо в `dashboard.json` уже вказано ідентифікатор джерела даних (`uid`), підставте свій: він видно в адресі сторінки джерела (`/connections/datasources/edit/<uid>`).

## 8. Результат

Дашборд оновлюється кожні 5 секунд.

![Дашборд](10-grafana-dashboard.jpg)

*Рис. 10. Дашборд: CPU, пам'ять, вхідний і вихідний мережевий трафік*

![Дашборд, нижня частина](11-grafana-dashboard-bottom.jpg)

*Рис. 11. Дашборд: вільне місце на дисках і стан цілей Prometheus*

Запити панелей (PromQL):

| Панель | Запит |
|---|---|
| CPU, % | `100 - (avg(rate(windows_cpu_time_seconds_total{mode="idle"}[1m])) * 100)` |
| Пам'ять, % | `100 - (windows_memory_physical_free_bytes / windows_memory_physical_total_bytes * 100)` |
| Мережа, прийнято | `sum by (nic) (rate(windows_net_bytes_received_total[1m]))` |
| Мережа, відправлено | `sum by (nic) (rate(windows_net_bytes_sent_total[1m]))` |
| Вільне місце на дисках, % | `windows_logical_disk_free_bytes / windows_logical_disk_size_bytes * 100` |
| Стан цілей | `up` |

## Висновок

Налаштовано збір метрик через windows_exporter, їх зберігання в Prometheus і відображення в Grafana. Дашборд показує завантаження процесора, пам'яті, трафік мережевих адаптерів і стан самих сервісів моніторингу.