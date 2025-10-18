# 🔙 Backend режим (v1.x)

**🌐 Язык**: [English](Backend-Mode) | **Русский**

Backend режим позволяет получить доступ к Docker контейнерам из любой точки мира через ZeroTier сеть. Это оригинальный режим, доступный в v1.x (тег `:latest`).

## 🎯 Сценарии использования

- **Удалённый доступ**: Доступ к домашней лаборатории откуда угодно
- **Разработка**: Подключение к dev окружениям удалённо
- **SSH доступ**: Безопасные SSH туннели через ZeroTier
- **Файловые сервисы**: Удалённый rsync, NAS, backup сервисы
- **IoT**: Подключение IoT устройств и сервисов через сети

## 📊 Архитектура

```
┌─────────────────┐    ZeroTier     ┌─────────────────┐
│  Удалённый      │◄──────────────►│  Sidecar        │
│  Клиент         │                │  Контейнер      │
│ (Дом/Офис)      │                └─────────────────┘
└─────────────────┘                         │
                                   Docker Network
                                            │
                                   ┌─────────────────┐
                                   │  Целевой Сервис │
                                   │  (web/ssh/etc)  │
                                   └─────────────────┘
```

**Поток трафика**: Удалённый клиент → ZeroTier сеть → Sidecar контейнер → Docker сеть → Целевой сервис

## 🚀 Быстрая настройка

### 1. Базовая конфигурация

**docker-compose.yml**:
```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:latest
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    networks:
      - app_network
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

  # Ваши целевые сервисы
  web-server:
    image: nginx:alpine
    networks:
      - app_network

  ssh-server:
    image: linuxserver/openssh-server
    networks:
      - app_network

networks:
  app_network:
    name: my_app_network
```

**.env**:
```bash
# ZeroTier Network ID
ZT_NETWORK=1234567890abcdef

# Правила проброса портов
PORT_FORWARD=80:web-server:80,22:ssh-server:22
```

### 2. Запуск сервисов

```bash
docker-compose up -d
```

### 3. Авторизация устройства

1. Перейдите на [my.zerotier.com](https://my.zerotier.com/)
2. Кликните на вашу сеть
3. Найдите секцию "Members"
4. Найдите ваше устройство (проверьте время подключения)
5. Поставьте галочку "Auth"
6. Подождите 10-30 секунд для назначения IP

### 4. Получение ZeroTier IP

```bash
docker exec zerotier-sidecar zerotier-cli listnetworks
```

Пример вывода:
```
200 listnetworks 1234567890abcdef my-network aa:bb:cc:dd:ee:ff OK PRIVATE zt0 10.147.20.5/24
```

Ваш ZeroTier IP: `10.147.20.5`

### 5. Доступ к сервисам

С любого устройства в ZeroTier сети:

```bash
# Веб-сервер
curl http://10.147.20.5:80

# SSH сервер
ssh user@10.147.20.5 -p 22
```

## 💡 Частые примеры

### Пример 1: Веб-приложение

Доступ к полному веб-стеку (nginx, app, database) удалённо:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=80:nginx:80,443:nginx:443,5432:postgres:5432
```

**Доступ**:
```bash
# Веб-интерфейс
https://10.147.20.5:443

# Прямой доступ к БД (для бэкапов, миграций)
psql -h 10.147.20.5 -p 5432 -U postgres
```

### Пример 2: Домашняя лаборатория

Доступ к множественным домашним сервисам:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=22:ssh-server:22,873:rsync-server:873,8080:portainer:9000,3000:grafana:3000
```

**Доступ**:
```bash
# SSH доступ
ssh admin@10.147.20.5 -p 22

# Rsync бэкап
rsync -avz /local/path/ rsync://10.147.20.5:873/backup/

# Portainer dashboard
http://10.147.20.5:8080

# Grafana мониторинг
http://10.147.20.5:3000
```

### Пример 3: Dev окружение

Удалённый доступ к dev окружению:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=8000:django:8000,3000:react:3000,5432:postgres:5432,6379:redis:6379
```

**Доступ**:
```bash
# Backend API
http://10.147.20.5:8000/api

# Frontend
http://10.147.20.5:3000

# База данных
psql -h 10.147.20.5 -p 5432

# Redis
redis-cli -h 10.147.20.5 -p 6379
```

### Пример 4: Файловый сервер (NAS)

Доступ к сетевому хранилищу удалённо:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=445:samba:445,2049:nfs:2049,873:rsync:873
```

**Доступ**:
```bash
# SMB/Samba
mount -t cifs //10.147.20.5/share /mnt/remote

# NFS
mount -t nfs 10.147.20.5:/export /mnt/nfs

# Rsync
rsync -avz 10.147.20.5::module /local/backup/
```

## 🔐 Лучшие практики безопасности

### 1. Изоляция сети

Используйте выделенные Docker сети:

```yaml
networks:
  zerotier_net:
    name: zerotier_network
    internal: false  # Разрешить внешний доступ

  backend_net:
    name: backend_network
    internal: true  # Изолированный backend
```

### 2. Минимальная публикация портов

Пробрасывайте только нужные порты:

```bash
# ❌ Плохо: Публикация всего
PORT_FORWARD=22:server:22,80:server:80,443:server:443,3306:server:3306,5432:server:5432

# ✅ Хорошо: Только необходимое
PORT_FORWARD=80:web:80,443:web:443
```

### 3. ZeroTier Flow Rules

Добавьте flow rules в ZeroTier Central для ограничения доступа:

```
# Разрешить только определённые порты
accept ipprotocol tcp and dport 80;
accept ipprotocol tcp and dport 443;
drop;
```

## 🔧 Продвинутая конфигурация

### Использование IP адресов вместо имён

Если резолвинг имён контейнеров не работает:

```bash
# Найдите IP контейнера
docker inspect web-server | grep IPAddress

# Используйте IP в PORT_FORWARD
PORT_FORWARD=80:172.18.0.5:80
```

### Множественные ZeroTier сети

Подключение к нескольким сетям:

**.env**:
```bash
ZT_NETWORK=network1_id,network2_id,network3_id
PORT_FORWARD=80:web:80
```

### Сохранение Identity

Сохранение ZeroTier identity между перезапусками:

```yaml
volumes:
  - ./sidecar-data:/var/lib/zerotier-one  # Постоянное хранилище
```

**Бэкап**:
```bash
# Бэкап identity
tar -czf zerotier-backup.tar.gz sidecar-data/

# Восстановление identity
tar -xzf zerotier-backup.tar.gz
```

## 📊 Мониторинг

### Проверка статуса подключения

```bash
# ZeroTier статус
docker exec zerotier-sidecar zerotier-cli status

# Список сетей
docker exec zerotier-sidecar zerotier-cli listnetworks

# Пиры
docker exec zerotier-sidecar zerotier-cli listpeers
```

### Просмотр проброса портов

```bash
# Проверка логов проброса портов
docker logs zerotier-sidecar | grep "Port forwarding"
```

Ожидаемый вывод:
```
✅ Port forwarding: 80 → web-server:80 (172.18.0.5)
✅ Port forwarding: 22 → ssh-server:22 (172.18.0.4)
```

### Проверка связности

```bash
# Из sidecar к целевому сервису
docker exec zerotier-sidecar ping web-server

# Из ZeroTier сети к sidecar
ping 10.147.20.5

# Проверка конкретного порта
telnet 10.147.20.5 80
```

## 🐛 Решение проблем

### Порт недоступен

```bash
# 1. Проверьте что сервис запущен
docker ps | grep web-server

# 2. Проверьте логи проброса портов
docker logs zerotier-sidecar | grep "Port forwarding"

# 3. Проверьте локально
docker exec zerotier-sidecar curl http://web-server:80

# 4. Проверьте iptables
docker exec zerotier-sidecar iptables -L -n
```

### Имя контейнера не резолвится

```bash
# 1. Проверьте что контейнеры в одной сети
docker network inspect my_app_network

# 2. Проверьте DNS резолвинг
docker exec zerotier-sidecar nslookup web-server

# 3. Используйте IP как запасной вариант
docker inspect web-server | grep IPAddress
PORT_FORWARD=80:172.18.0.5:80
```

### ZeroTier не подключается

```bash
# 1. Проверьте ZeroTier статус
docker exec zerotier-sidecar zerotier-cli status

# 2. Проверьте авторизацию сети
# Перейдите на my.zerotier.com и проверьте что устройство авторизовано

# 3. Переподключитесь к сети
docker exec zerotier-sidecar zerotier-cli leave <network_id>
docker exec zerotier-sidecar zerotier-cli join <network_id>
```

## 📚 Связанная документация

- **[Справочник конфигурации](Configuration.ru)** - Все параметры настройки
- **[Troubleshooting](Troubleshooting.ru)** - Частые проблемы и решения
- **[FAQ](FAQ.ru)** - Часто задаваемые вопросы

---

**Нужен Gateway или Hybrid режим?** См. документацию [Gateway режима](Gateway-Mode.ru).
