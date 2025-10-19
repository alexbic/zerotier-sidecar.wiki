# 🌉 Gateway режим (v2.x)

**🌐 Язык**: [English](Gateway-Mode) | **Русский**

Gateway режим позволяет опубликовать ZeroTier сервисы в интернет. Трафик от интернет-клиентов перенаправляется к сервисам в вашей ZeroTier сети. Доступно в v2.x (тег `:gateway`).

## 🎯 Сценарии использования

- **Публичный API Gateway**: Публикация внутренних API в интернет
- **Удалённый доступ к сервисам**: Публичный доступ к ZeroTier сервисам
- **Временный публичный доступ**: Быстрые публичные URL для демо
- **Балансировка нагрузки**: Распределение интернет-трафика на ZeroTier узлы
- **CDN Origin**: Использование ZeroTier сервисов как origin для CDN

## 📊 Архитектура

```
┌─────────────────┐    Internet     ┌─────────────────┐
│  Интернет       │◄──────────────►│  Sidecar        │
│  Клиент         │                │  Контейнер      │
│ (Публичный)     │                │  (Public IP)    │
└─────────────────┘                └─────────────────┘
                                            │
                                      ZeroTier
                                            │
                                   ┌─────────────────┐
                                   │  ZeroTier       │
                                   │  Сервис         │
                                   │  (10.x.x.x)     │
                                   └─────────────────┘
```

**Поток трафика**: Интернет клиент → Публичный IP → Sidecar контейнер → ZeroTier сеть → Целевой сервис

## 📋 Предварительные требования

1. **Сервер с публичным IP**: VPS, облачная машина или домашний сервер с проброской портов
2. **ZeroTier сеть**: Сеть с целевыми сервисами
3. **Docker образ v2.x**: Используйте тег `:gateway`
4. **Открытые порты**: Убедитесь что нужные порты доступны из интернета

## 🚀 Быстрая настройка

### 1. Базовая конфигурация

**docker-compose.yml**:
```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # v2.x образ!
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    ports:
      - "80:80"
      - "443:443"
    networks:
      - default
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

networks:
  default:
    name: gateway_net
```

**.env**:
```bash
# ZeroTier Network ID
ZT_NETWORK=1234567890abcdef

# Включить Gateway режим
GATEWAY_MODE=true

# Проброс портов: PUBLIC_PORT:ZEROTIER_IP:SERVICE_PORT
PORT_FORWARD=80:10.147.20.10:8080,443:10.147.20.10:8443
```

### 2. Ключевые отличия от Backend режима

| Функция | Backend режим | Gateway режим |
|---------|---------------|---------------|
| **Тег образа** | `:latest` | `:gateway` |
| **Направление** | ZeroTier → Docker | Интернет → ZeroTier |
| **GATEWAY_MODE** | Не используется | `GATEWAY_MODE=true` |
| **Цель** | Имена/IP контейнеров | Только ZeroTier IP |
| **Порты** | Не нужна публикация | Нужна публикация портов |

**⚠️ ВАЖНО - Публикация портов в Gateway режиме**:

**Первый порт** в `PORT_FORWARD` (публичный порт) должен быть доступен клиентам. Есть два сценария:

**Сценарий 1: Прямой доступ из интернета** (sidecar открыт в интернет)
```yaml
services:
  zerotier-sidecar:
    environment:
      - PORT_FORWARD=80:10.147.20.5:8080,443:10.147.20.5:8443
    ports:
      - "80:80"    # ✅ ОБЯЗАТЕЛЬНО - публикуется на хост
      - "443:443"  # ✅ ОБЯЗАТЕЛЬНО - публикуется на хост
```

**Сценарий 2: За обратным прокси** (nginx/traefik впереди)
```yaml
services:
  zerotier-sidecar:
    environment:
      - PORT_FORWARD=80:10.147.20.5:8080
    expose:
      - "80"  # ✅ Только для Docker сети, НЕ на хост
    networks:
      - proxy_network  # ✅ ОБЯЗАТЕЛЬНО в одной сети с прокси

  nginx-proxy:
    image: nginx
    ports:
      - "80:80"  # Прокси публикует в интернет
    networks:
      - proxy_network  # ✅ ОБЯЗАТЕЛЬНО в одной сети с sidecar

networks:
  proxy_network:
```

- **`ports:`** - Публикует на хост (0.0.0.0:80 → контейнер:80)
- **`expose:`** - Делает порт доступным только для других контейнеров в той же сети
- При использовании обратного прокси, sidecar и прокси **ОБЯЗАТЕЛЬНО должны быть в одной Docker сети**

### 3. Запуск сервиса

```bash
docker-compose up -d
```

### 4. Проверка настройки

```bash
# Проверка ZeroTier подключения
docker exec zerotier-sidecar zerotier-cli listnetworks

# Проверка проброса портов
docker logs zerotier-sidecar | grep "Gateway mode"
```

Ожидаемый вывод:
```
✅ Gateway mode enabled
✅ Port forwarding: 80 → 10.147.20.10:8080
✅ Port forwarding: 443 → 10.147.20.10:8443
```

### 5. Проверка доступа

```bash
# Из интернета
curl http://YOUR_PUBLIC_IP:80
curl https://YOUR_PUBLIC_IP:443
```

## 💡 Частые примеры

### Пример 1: Публичный веб-сервер

Публикация внутреннего веб-сервера в интернет:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443
```

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    ports:
      - "80:80"
      - "443:443"
    # ... (стандартная конфигурация)
```

**Доступ**:
```bash
# Публичный доступ
http://your-server.com
https://your-server.com
```

### Пример 2: API Gateway

Публикация множественных API на разных портах:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true
PORT_FORWARD=8001:10.147.20.10:8000,8002:10.147.20.11:8000,8003:10.147.20.12:8000
```

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    ports:
      - "8001:8001"
      - "8002:8002"
      - "8003:8003"
    # ... (стандартная конфигурация)
```

**Доступ**:
```bash
# API 1
curl http://YOUR_IP:8001/api/v1/users

# API 2
curl http://YOUR_IP:8002/api/v1/products

# API 3
curl http://YOUR_IP:8003/api/v1/orders
```

### Пример 3: Временный доступ для демо

Быстрый публичный доступ для демонстраций:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true
PORT_FORWARD=3000:10.147.20.5:3000

# Опционально: Ограничение доступа по IP
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50
```

**Доступ**:
```bash
# URL для демо
http://YOUR_IP:3000
```

После демо:
```bash
# Остановка gateway
docker-compose down
```

## 🔐 Лучшие практики безопасности

### 1. IP фильтрация

Ограничение доступа для определённых IP:

**.env**:
```bash
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.5:80

# Разрешить только определённые IP
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50/32
```

### 2. Использование HTTPS

Всегда используйте TLS для публичных сервисов:

```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    ports:
      - "443:443"  # Только HTTPS
    # Не публикуйте порт 80 для production
```

### 3. Rate Limiting

Добавьте ограничение частоты запросов на целевом сервисе:

```nginx
# На ZeroTier сервисе (nginx)
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

server {
    location /api/ {
        limit_req zone=api burst=20;
    }
}
```

### 4. Минимальная публикация

Публикуйте только необходимое:

```bash
# ❌ Плохо: Публикация портов управления
PORT_FORWARD=80:10.147.20.5:80,22:10.147.20.5:22,3306:10.147.20.5:3306

# ✅ Хорошо: Только публичные сервисы
PORT_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443
```

### 5. ZeroTier Flow Rules

Добавьте ограничивающие flow rules:

```
# Разрешить только с gateway
accept ipsrc <GATEWAY_ZT_IP>;
drop;
```

### 6. Firewall правила

Настройте firewall хоста:

```bash
# Разрешить только определённые порты
ufw allow 80/tcp
ufw allow 443/tcp
ufw deny 22/tcp  # Блокировать SSH из интернета
```

## 🔧 Продвинутая конфигурация

### SSL/TLS Termination

Пусть ZeroTier сервис обрабатывает TLS:

**.env**:
```bash
GATEWAY_MODE=true
PORT_FORWARD=443:10.147.20.5:443
```

ZeroTier сервис (nginx) обрабатывает сертификаты:
```nginx
server {
    listen 443 ssl;
    ssl_certificate /etc/ssl/cert.pem;
    ssl_certificate_key /etc/ssl/key.pem;
}
```

### WebSocket поддержка

Gateway режим поддерживает WebSockets:

**.env**:
```bash
GATEWAY_MODE=true
PORT_FORWARD=8080:10.147.20.5:8080
```

Специальная конфигурация не нужна - WebSocket апгрейды работают автоматически.

## 📊 Мониторинг

### Статистика подключений

```bash
# Проверка активных подключений
docker exec zerotier-sidecar netstat -an | grep ESTABLISHED

# Проверка использования портов
docker exec zerotier-sidecar ss -tulpn
```

### Мониторинг трафика

```bash
# Мониторинг трафика
docker stats zerotier-sidecar

# Использование сети
docker exec zerotier-sidecar iftop -i zt0
```

## 🐛 Решение проблем

### Порт недоступен из интернета

```bash
# 1. Проверьте что порт опубликован
docker ps | grep zerotier-sidecar

# 2. Проверьте firewall хоста
sudo ufw status
sudo iptables -L -n

# 3. Проверьте локально
curl http://localhost:80

# 4. Проверьте что gateway режим включён
docker logs zerotier-sidecar | grep "Gateway mode"
```

### Не могу достучаться до ZeroTier сервиса

```bash
# 1. Проверьте ZeroTier подключение
docker exec zerotier-sidecar zerotier-cli listnetworks

# 2. Проверьте доступность ZeroTier сервиса
docker exec zerotier-sidecar ping 10.147.20.5

# 3. Проверьте порт сервиса
docker exec zerotier-sidecar curl http://10.147.20.5:8080

# 4. Проверьте что ZeroTier сервис запущен
# (с другого ZeroTier устройства)
ping 10.147.20.5
curl http://10.147.20.5:8080
```

### Неправильная версия образа

```bash
# Проверьте что используете gateway тег
docker inspect zerotier-sidecar | grep Image

# Должно показать: alexbic/zerotier-sidecar:gateway

# Если нет, обновите docker-compose.yml
image: alexbic/zerotier-sidecar:gateway
docker-compose pull
docker-compose up -d
```

## 🔄 Сравнение Gateway vs Backend

| Функция | Backend режим | Gateway режим |
|---------|---------------|---------------|
| **Docker образ** | `:latest` (v1.x) | `:gateway` (v2.x) |
| **Направление трафика** | ZeroTier → Контейнеры | Интернет → ZeroTier |
| **Основное применение** | Удалённый доступ к Docker | Публичный доступ к ZeroTier |
| **Формат цели** | Имена/IP контейнеров | Только ZeroTier IP |
| **Публикация портов** | Не требуется | Требуется |
| **GATEWAY_MODE** | N/A | Должен быть `true` |
| **Публичный IP** | Не требуется | Требуется |

## 📚 Связанная документация

- **[Hybrid режим](Hybrid-Mode.ru)** - Комбинация Backend + Gateway
- **[Справочник конфигурации](Configuration.ru)** - Все параметры настройки
- **[Troubleshooting](Troubleshooting.ru)** - Частые проблемы и решения
- **[FAQ](FAQ.ru)** - Часто задаваемые вопросы

---

**Нужны оба направления?** См. документацию [Hybrid режима](Hybrid-Mode.ru).
