# 🔄 Hybrid режим (v2.x)

**🌐 Язык**: [English](Hybrid-Mode) | **Русский**

> **⚠️ ВАЖНО - Текущая конфигурация**:
>
> В текущей версии (v2.0.x) используйте переменную **`PORT_FORWARD`** для всех правил проброса портов в Hybrid режиме.
>
> Переменные `BACKEND_FORWARD` и `GATEWAY_FORWARD`, упомянутые в примерах ниже - это **планируемый функционал** для будущих версий. Они позволят раздельную конфигурацию для Backend и Gateway правил.
>
> **Сейчас**: Объединяйте все правила в `PORT_FORWARD=8080:web:80,80:10.147.20.5:80` - sidecar автоматически определяет направление по IP адресу.

Hybrid режим объединяет Backend и Gateway режимы в одном развёртывании. Обрабатывает двунаправленный трафик: доступ к Docker контейнерам из ZeroTier И публикация ZeroTier сервисов в интернет. Доступно в v2.x (тег `:gateway`).

## 🎯 Сценарии использования

- **Полный двунаправленный доступ**: И удалённый доступ, и публичная публикация
- **Development Gateway**: Доступ к внутренним dev инструментам + публикация staging для клиентов
- **Гибридная инфраструктура**: Микс приватных и публичных сервисов
- **Гибкое развёртывание**: Один контейнер для всех сетевых потребностей
- **Экономия**: Один gateway для множественных паттернов трафика

## 📊 Архитектура

```
┌─────────────────┐    Internet     ┌─────────────────┐
│  Интернет       │◄──────────────►│                 │
│  Клиент         │                │  Sidecar        │
│ (Публичный)     │                │  Контейнер      │
└─────────────────┘                │  (Hybrid Mode)  │
                                   │                 │
┌─────────────────┐   ZeroTier     │                 │
│  Удалённый      │◄──────────────►│                 │
│  Клиент         │                └─────────────────┘
│ (ZeroTier)      │                    │         │
└─────────────────┘              Docker │   ZeroTier
                                        │         │
                              ┌─────────┘         └─────────┐
                              ↓                             ↓
                    ┌──────────────────┐      ┌──────────────────┐
                    │  Docker          │      │  ZeroTier        │
                    │  Контейнеры      │      │  Сервисы         │
                    └──────────────────┘      └──────────────────┘
```

**Потоки трафика**:
1. Интернет клиент → Публичный IP → Sidecar → ZeroTier сеть → ZeroTier сервис
2. ZeroTier клиент → ZeroTier сеть → Sidecar → Docker сеть → Docker контейнер

## 📋 Предварительные требования

1. **Docker образ v2.x**: Используйте тег `:gateway` (имеет оба режима)
2. **ZeroTier сеть**: Сеть с целевыми сервисами
3. **Сервер с публичным IP**: Для Gateway функциональности
4. **Docker сервисы**: Локальные контейнеры для доступа
5. **Открытые порты**: Для публичных сервисов

## 🚀 Быстрая настройка

### 1. Базовая конфигурация

**docker-compose.yml**:
```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # v2.x образ
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    ports:
      # Gateway режим порты (публичные)
      - "80:80"
      - "443:443"
    networks:
      - app_network
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

  # Локальные Docker сервисы (Backend режим цели)
  web:
    image: nginx:alpine
    networks:
      - app_network

  api:
    image: myapi:latest
    networks:
      - app_network

networks:
  app_network:
    name: hybrid_network
```

**.env**:
```bash
# ZeroTier Network ID
ZT_NETWORK=1234567890abcdef

# Включить Gateway режим
GATEWAY_MODE=true

# Backend режим: ZeroTier → Docker контейнеры
# Использует имена контейнеров
BACKEND_FORWARD=8080:web:80,8081:api:3000

# Gateway режим: Интернет → ZeroTier сервисы
# Использует ZeroTier IP
GATEWAY_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443

# Комбинированный (альтернативный синтаксис)
# PORT_FORWARD=8080:web:80,80:10.147.20.10:80
```

### 2. Объяснение конфигурации

**Подход с двумя переменными** (Рекомендуется):
```bash
GATEWAY_MODE=true

# Backend: имена контейнеров или локальные IP
BACKEND_FORWARD=8080:web:80,22:ssh-server:22

# Gateway: только ZeroTier IP
GATEWAY_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443
```

**Подход с одной переменной**:
```bash
GATEWAY_MODE=true

# Микс обоих в PORT_FORWARD
# Имена контейнеров → Backend режим
# ZeroTier IP (10.x) → Gateway режим
PORT_FORWARD=8080:web:80,80:10.147.20.5:80
```

**⚠️ ВАЖНО - Публикация портов**:
- **Порты Backend режима** (8080 в примере): НЕ нужно публиковать
- **Порты Gateway режима** (80, 443 в примере): **ОБЯЗАТЕЛЬНО публиковать** в секции `ports:`

**Пример**:
```yaml
ports:
  - "80:80"    # ✅ Gateway режим - обязательно публиковать
  - "443:443"  # ✅ Gateway режим - обязательно публиковать
  # 8080 НЕ публикуется - Backend режим не требует этого
environment:
  - BACKEND_FORWARD=8080:web:80      # 8080 нет в ports: (ОК)
  - GATEWAY_FORWARD=80:10.147.20.5:80  # 80 есть в ports: (ОБЯЗАТЕЛЬНО)
```

### 3. Запуск сервисов

```bash
docker-compose up -d
```

### 4. Проверка настройки

```bash
# Проверка что оба режима активны
docker logs zerotier-sidecar

# Должно показать:
# ✅ Gateway mode enabled
# ✅ Port forwarding: 80 → 10.147.20.5:80 (Gateway)
# ✅ Port forwarding: 8080 → web:80 (Backend)
```

### 5. Проверка доступа

**Gateway режим** (из интернета):
```bash
curl http://YOUR_PUBLIC_IP:80
curl https://YOUR_PUBLIC_IP:443
```

**Backend режим** (из ZeroTier клиента):
```bash
# Сначала получите ZeroTier IP sidecar
docker exec zerotier-sidecar zerotier-cli listnetworks

# Доступ из ZeroTier сети
curl http://SIDECAR_ZT_IP:8080  # → web:80
curl http://SIDECAR_ZT_IP:8081  # → api:3000
```

## 💡 Частые примеры

### Пример 1: Dev окружение с публичным Staging

Внутренние dev инструменты + публичный staging доступ:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Backend: Dev инструменты (только ZeroTier доступ)
BACKEND_FORWARD=3000:frontend-dev:3000,8000:api-dev:8000,5432:postgres:5432

# Gateway: Staging (публичный доступ)
GATEWAY_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443
```

**Доступ**:
```bash
# Dev команда (через ZeroTier)
http://10.147.20.5:3000    # Frontend dev
http://10.147.20.5:8000    # API dev
psql -h 10.147.20.5 -p 5432  # База данных

# Клиенты (через интернет)
https://staging.example.com  # Публичный staging (→ Gateway → 10.147.20.10)
```

### Пример 2: Домашняя лаборатория + Публичные сервисы

Приватные домашние сервисы + выборочный публичный доступ:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Backend: Приватные сервисы
BACKEND_FORWARD=22:ssh:22,873:rsync:873,9000:portainer:9000,8086:influxdb:8086

# Gateway: Публичный блог
GATEWAY_FORWARD=80:10.147.20.20:80,443:10.147.20.20:443
```

**Доступ**:
```bash
# Приватные (только ZeroTier)
ssh admin@10.147.20.5 -p 22
http://10.147.20.5:9000  # Portainer

# Публичные (интернет)
https://blog.example.com  # Публичный блог
```

### Пример 3: Admin инструменты + Публичный сайт

Приватный admin доступ + публичный сайт:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Backend: Admin инструменты (безопасные)
BACKEND_FORWARD=9001:grafana:3000,9002:prometheus:9090,9003:admin-panel:8080

# Gateway: Публичный сайт
GATEWAY_FORWARD=80:10.147.20.50:80,443:10.147.20.50:443

# Опционально: Ограничение публичного доступа
ALLOWED_SOURCES=203.0.113.0/24
```

**Доступ**:
```bash
# Admin (только ZeroTier)
http://10.147.20.5:9001  # Grafana
http://10.147.20.5:9002  # Prometheus
http://10.147.20.5:9003  # Admin панель

# Публичный
https://www.example.com   # Сайт
```

## 🔐 Лучшие практики безопасности

### 1. Разделяйте Backend и Gateway порты

Никогда не пересекайте номера портов:

```bash
# ❌ Плохо: Один порт для обоих
BACKEND_FORWARD=80:web:80
GATEWAY_FORWARD=80:10.147.20.5:80  # Конфликт!

# ✅ Хорошо: Разные порты
BACKEND_FORWARD=8080:web:80
GATEWAY_FORWARD=80:10.147.20.5:80
```

### 2. Ограничьте Gateway IP фильтрацией

```bash
GATEWAY_MODE=true
GATEWAY_FORWARD=80:10.147.20.5:80

# Разрешить только определённые IP для Gateway
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50
```

Backend режим (ZeroTier) автоматически ограничен ZeroTier сетью.

### 3. Используйте разные сети

Изолируйте backend сервисы:

```yaml
services:
  zerotier-sidecar:
    networks:
      - frontend_net   # Gateway цели
      - backend_net    # Backend цели

  public-web:
    networks:
      - frontend_net

  private-db:
    networks:
      - backend_net    # Недоступно из Gateway
```

### 4. Firewall правила

```bash
# Firewall хоста
ufw allow 80/tcp    # Только Gateway
ufw allow 443/tcp   # Только Gateway
ufw deny 8080/tcp   # Backend порты не опубликованы

# ZeroTier flow rules
# Разрешить Backend трафик только из ZeroTier
accept ipsrc <ZT_NETWORK_RANGE>;
drop;
```

### 5. Минимальная публичная публикация

```bash
# Публикуйте только то, что должно быть публичным
GATEWAY_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443

# Держите управление/admin только на Backend
BACKEND_FORWARD=22:ssh:22,9000:admin:9000
```

## 📊 Мониторинг

### Разделение трафика

```bash
# Мониторинг Gateway трафика (из интернета)
docker exec zerotier-sidecar netstat -an | grep ':80\|:443'

# Мониторинг Backend трафика (из ZeroTier)
docker exec zerotier-sidecar netstat -an | grep ':8080\|:8081'
```

### Разделение логов

```bash
# Gateway режим логи
docker logs zerotier-sidecar 2>&1 | grep -i gateway

# Backend режим логи
docker logs zerotier-sidecar 2>&1 | grep -i backend

# Логи проброса портов
docker logs zerotier-sidecar 2>&1 | grep "Port forwarding"
```

## 🐛 Решение проблем

### Конфликты портов

```bash
# Проверка конфликтов
docker exec zerotier-sidecar netstat -tuln | grep LISTEN

# Убедитесь в отсутствии пересечений
BACKEND_FORWARD=8080:web:80   # OK
GATEWAY_FORWARD=80:10.147.20.5:80  # OK (другой порт)
```

### Gateway не работает

```bash
# 1. Проверьте что GATEWAY_MODE включён
docker logs zerotier-sidecar | grep "Gateway mode"

# 2. Проверьте v2.x образ
docker inspect zerotier-sidecar | grep Image
# Должно показать: gateway tag

# 3. Проверьте что порты опубликованы
docker ps | grep zerotier-sidecar
# Должно показать: 0.0.0.0:80->80/tcp
```

### Backend не работает

```bash
# 1. Проверьте сеть контейнера
docker network inspect hybrid_network

# 2. Проверьте DNS резолвинг
docker exec zerotier-sidecar nslookup web

# 3. Проверьте локальную связность
docker exec zerotier-sidecar curl http://web:80
```

## 📊 Сравнение режимов

| Функция | Backend только | Gateway только | Hybrid режим |
|---------|----------------|----------------|--------------|
| **Образ** | `:latest` v1.x | `:gateway` v2.x | `:gateway` v2.x |
| **ZT→Docker** | ✅ Да | ❌ Нет | ✅ Да |
| **Интернет→ZT** | ❌ Нет | ✅ Да | ✅ Да |
| **Публикация портов** | Не нужна | Требуется | Требуется (только Gateway) |
| **GATEWAY_MODE** | N/A | `true` | `true` |
| **Переменные конфигурации** | PORT_FORWARD | PORT_FORWARD | BACKEND_FORWARD + GATEWAY_FORWARD |
| **Публичный IP** | Не нужен | Требуется | Требуется |
| **Применение** | Удалённый доступ | Публичная публикация | Оба |

## 📚 Связанная документация

- **[Backend режим](Backend-Mode.ru)** - Детали ZeroTier → Docker
- **[Gateway режим](Gateway-Mode.ru)** - Детали Интернет → ZeroTier
- **[Справочник конфигурации](Configuration.ru)** - Все параметры настройки
- **[Troubleshooting](Troubleshooting.ru)** - Частые проблемы и решения
- **[FAQ](FAQ.ru)** - Часто задаваемые вопросы

---

**Нужна помощь?** См. [Troubleshooting](Troubleshooting.ru) или откройте issue на [GitHub](https://github.com/alexbic/zerotier-sidecar/issues).
