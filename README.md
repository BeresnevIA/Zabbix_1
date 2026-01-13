# Домашнее задание к занятию «Система мониторинга Zabbix»
Выполнил: Береснев Игорь Андреевич

---

## Задание 1. Установка Zabbix Server с веб-интерфейсом

### 1.1 Команды установки Zabbix Server

```bash
sudo apt update
sudo apt upgrade -y

sudo apt install -y postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql

sudo -u postgres psql -c "CREATE USER zabbix WITH PASSWORD 'Zabbix123';"
sudo -u postgres psql -c "CREATE DATABASE zabbix OWNER zabbix;"

sudo apt install -y php8.1 php8.1-cli php8.1-common php8.1-pgsql php8.1-mbstring php8.1-gd php8.1-xml php8.1-bcmath php8.1-curl

wget https://repo.zabbix.com/zabbix/6.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_6.0-4+ubuntu22.04_all.deb
sudo dpkg -i zabbix-release_6.0-4+ubuntu22.04_all.deb
sudo apt update

sudo apt install -y zabbix-server-pgsql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent

sudo zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

sudo tee /etc/zabbix/zabbix_server.conf << 'EOF'
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=Zabbix123
DBPort=5432
ListenPort=10051
LogFile=/var/log/zabbix/zabbix_server.log
EOF
sudo chown zabbix:zabbix /etc/zabbix/zabbix_server.conf

sudo sed -i "s/;date.timezone =/date.timezone = Europe/Moscow/" /etc/php/8.1/apache2/php.ini
sudo sed -i "s/^post_max_size =.*/post_max_size = 16M/" /etc/php/8.1/apache2/php.ini
sudo sed -i "s/^max_execution_time =.*/max_execution_time = 300/" /etc/php/8.1/apache2/php.ini
sudo sed -i "s/^max_input_time =.*/max_input_time = 300/" /etc/php/8.1/apache2/php.ini

sudo ln -sf /usr/share/zabbix /var/www/html/zabbix
sudo mkdir -p /var/log/zabbix /var/run/zabbix
sudo chown -R zabbix:zabbix /var/log/zabbix /var/run/zabbix

sudo tee /etc/apache2/conf-available/zabbix.conf << 'EOF'
Alias /zabbix /usr/share/zabbix
<Directory "/usr/share/zabbix">
Options FollowSymLinks
AllowOverride All
Require all granted
</Directory>
EOF

sudo a2enconf zabbix

sudo systemctl start zabbix-server
sudo systemctl restart apache2 zabbix-agent
sudo systemctl enable zabbix-server apache2 zabbix-agent
sudo systemctl reload apache2
```

### 1.2 Проверка работы Zabbix Server

```bash
sudo systemctl status zabbix-server | head -5
sudo systemctl status apache2 | head -5

sudo netstat -tlnp | grep -E '(10051|80)'

curl -I http://localhost/zabbix/
```

### 1.3 Скриншот Global View (Dashboard)

![Zabbix Dashboard](screenshots/zabbix_dashboard.png)

**На скриншоте видно:**
- **Zabbix server is running**: Yes (сервер работает)
- **Number of hosts**: 1 enabled / 0 disabled (1 хост активен)
- **CPU utilization**: 5.26% (нагрузка на процессор)
- **Number of items**: 129 total, 118 enabled (метрики собираются)
- **No current problems** — система работает стабильно

---

## Задание 2. Установка Zabbix Agent на два хоста

### 2.1 Команды установки Zabbix Agent

```bash
sudo apt update
sudo apt install -y zabbix-agent

sudo tee /etc/zabbix/zabbix_agentd.conf << 'EOF'
Server=127.0.0.1
ServerActive=127.0.0.1
Hostname=Local-Second-Host
ListenPort=10085
EOF

sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent
```

### 2.2 Проверка подключения агентов

```bash
sudo zabbix_get -s 127.0.0.1 -k "agent.ping"

sudo zabbix_get -s 127.0.0.1 -p 10085 -k "agent.ping"

sudo zabbix_get -s 127.0.0.1 -k "agent.version"
sudo zabbix_get -s 127.0.0.1 -p 10085 -k "agent.version"

sudo zabbix_get -s 127.0.0.1 -k "system.uptime"
sudo zabbix_get -s 127.0.0.1 -p 10085 -k "system.uptime"

sudo zabbix_get -s 127.0.0.1 -k "system.cpu.util[,idle]"
sudo zabbix_get -s 127.0.0.1 -p 10085 -k "system.cpu.util[,idle]"

sudo zabbix_get -s 127.0.0.1 -k "vm.memory.size[available]"
sudo zabbix_get -s 127.0.0.1 -p 10085 -k "vm.memory.size[available]"

sudo zabbix_get -s 127.0.0.1 -k "vfs.fs.size[/,pfree]"
sudo zabbix_get -s 127.0.0.1 -p 10085 -k "vfs.fs.size[/,pfree]"

sudo tail -5 /var/log/zabbix/zabbix_agentd.log
sudo grep -i "listening" /var/log/zabbix/zabbix_agentd.log
```

### 2.3 Скриншот раздела Configuration > Hosts

![Configuration Hosts](screenshots/zabbix_hosts.png)

**На скриншоте видно:**
1. **Два активных хоста:**
   - `Zabbix server` — основной сервер (порт 10050)
   - `Local-Second-Host` — второй агент (порт 10085)
2. **Статус:** Оба хоста **Enabled** (включены)
3. **Доступность:** Зелёные индикаторы показывают, что агенты доступны (Available)
4. **Интерфейсы:** Оба используют IP-адрес 127.0.0.1
5. **Подтверждение подключения:** Агенты успешно подключены к серверу Zabbix

**Вывод:** Оба Zabbix Agent работают и подключены к серверу.

### 2.4 Скриншот лога Zabbix Agent

![Zabbix Agent Log](screenshots/zabbix_agent_log.png)


### 2.5 Скриншот раздела Monitoring > Latest Data
![Latest Data](screenshots/zabbix_latest_data.png)

**Собираемые метрики с обоих хостов:**

1. **Дисковое пространство (/):**
   - Свободные inodes: 84.98%
   - Использование диска: ~54.41%
   - Общий размер: 23.94 GB
   - Используемое пространство: 12.35 GB

2. **Сетевой интерфейс (enp0s3):**
   - Входящий трафик: 7.1-18.69 Kbps
   - Исходящий трафик: 4.87-8.18 Kbps
   - Ошибок пакетов: 0
   - Отброшенных пакетов: 0
   - Тип интерфейса: Ethernet

## Итоги выполнения домашнего задания

###  Задание 1: Установка Zabbix Server — ВЫПОЛНЕНО
1. **Установлен и настроен Zabbix Server 6.0** на Ubuntu 22.04
2. **PostgreSQL** настроен как база данных для Zabbix
3. **Веб-интерфейс Apache + PHP** корректно работает
4. **Все службы запущены:** zabbix-server, apache2, postgresql
5. **Веб-интерфейс доступен** по адресу `http://localhost/zabbix/`

**Подтверждение:** Скриншот Global View показывает работу сервера, сбор 129 метрик, 0 проблем.

###  Задание 2: Установка Zabbix Agent на два хоста — ВЫПОЛНЕНО
1. **Два агента успешно установлены и подключены:**
   - `Zabbix server` (основной хост, порт 10050)
   - `Local-Second-Host` (второй агент, порт 10085)
2. **Агенты доступны** (зелёный статус в разделе Configuration → Hosts)
3. **Данные успешно собираются** с обоих хостов:
   - Использование диска (~54%)
   - Сетевой трафик (7-18 Kbps)
   - Системные метрики
4. **Интервал обновления:** 20-60 секунд (актуальные данные)

**Подтверждение:**
- Скриншот Configuration → Hosts: оба агента подключены
- Скриншот Monitoring → Latest Data: данные поступают от обоих хостов
- Скриншот лога агента: агент успешно запущен

---
## Общий вывод
**Все обязательные задания выполнены полностью.** 
Система мониторинга Zabbix настроена и функционирует корректно:
- Сервер собирает и обрабатывает данные
- Агенты на двух хостах подключены и отправляют метрики
- Веб-интерфейс отображает актуальную информацию
- Система готова к использованию для мониторинга инфраструктуры

**Результат соответствует всем требованиям домашнего задания.**

