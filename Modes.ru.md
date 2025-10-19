# 🔄 Режимы работы

**🌐 Язык**: [English](Modes) | **Русский**

ZeroTier Sidecar поддерживает три режима работы для разных сетевых сценариев.

## 📊 Краткое сравнение

| Режим | Направление | Версия | Применение |
|-------|-------------|--------|------------|
| **Backend** | ZeroTier → Docker | v1.x, v2.x | Удалённый доступ к локальным сервисам |
| **Gateway** | Интернет → ZeroTier | Только v2.x | Публикация ZeroTier сервисов в интернет |
| **Hybrid** | Оба направления | Только v2.x | Комбинированный удалённый + публичный доступ |

**Потоки трафика**:
```
Backend:  ZeroTier сеть → Sidecar → Docker контейнеры
Gateway:  Интернет → Sidecar → ZeroTier сеть
Hybrid:   Интернет/ZeroTier → Sidecar → ZeroTier/Docker
```

---

## 🔙 Backend режим

**Назначение**: Доступ к Docker контейнерам из ZeroTier сети.

**Как работает**:
1. Подключение к ZeroTier сети
2. Проброс портов из ZeroTier в Docker контейнеры
3. Доступ через ZeroTier IP

**Ключевые особенности**:
- ✅ Порты НЕ публикуются в интернет (безопаснее)
- ✅ Доступ к сервисам по имени контейнера
- ✅ Доступно в v1.x и v2.x

### Конфигурация

**Минимальный docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:latest  # или :gateway для v2.x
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

  # Ваше приложение
  web:
    image: nginx:alpine
    networks:
      - app_network

networks:
  app_network:
```

**.env**:
```bash
ZT_NETWORK=your_zerotier_network_id
PORT_FORWARD=8080:web:80,8081:api:3000
# GATEWAY_MODE не нужен (по умолчанию false)
```

**Доступ**:
```bash
# С любого устройства в ZeroTier сети:
curl http://SIDECAR_ZT_IP:8080  # → web:80
curl http://SIDECAR_ZT_IP:8081  # → api:3000
```

### Сценарии использования

**1. Доступ к домашней лаборатории**
```bash
# Доступ к домашним сервисам из любой точки
PORT_FORWARD=22:ssh-server:22,873:nas:873,9000:portainer:9000
```

**2. Среда разработки**
```bash
# Удалённый доступ к dev сервисам
PORT_FORWARD=3000:frontend:3000,8000:backend:8000,5432:postgres:5432
```

**3. Многоконтейнерный стек**
```bash
# Доступ ко всему стеку приложения
PORT_FORWARD=80:nginx:80,3000:app:3000,6379:redis:6379,5432:db:5432
```

---

## 🌉 Gateway режим

**Назначение**: Публикация ZeroTier сервисов в интернет.

**Как работает**:
1. Публикация портов в интернет (через `ports:`)
2. Проброс интернет трафика в ZeroTier сеть
3. Доступ из любой точки через публичный IP

**Ключевые особенности**:
- ✅ Делает ZeroTier сервисы публично доступными
- ✅ Поддержка IP фильтрации (`ALLOWED_SOURCES`)
- ✅ Доступно только в v2.x (тег `:gateway`)

### Конфигурация

**⚠️ ВАЖНО**: Gateway режим **требует** публикации портов!

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # требуется v2.x
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    ports:
      - "80:80"      # ⚠️ ОБЯЗАТЕЛЬНО - публикация на хост
      - "443:443"
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN
```

**.env**:
```bash
ZT_NETWORK=your_zerotier_network_id
GATEWAY_MODE=true  # Включить Gateway режим
PORT_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443

# Опционально: ограничение доступа по IP
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50
```

**Доступ**:
```bash
# Из любой точки интернета:
curl http://YOUR_PUBLIC_IP:80   # → 10.147.20.10:80 (через ZeroTier)
curl https://YOUR_PUBLIC_IP:443 # → 10.147.20.10:443 (через ZeroTier)
```

### Сценарии публикации портов

**Сценарий 1: Прямой доступ из интернета**
```yaml
services:
  zerotier-sidecar:
    ports:
      - "80:80"    # Опубликовано на хосте (0.0.0.0:80)
      - "443:443"
```

**Сценарий 2: За reverse proxy**
```yaml
services:
  nginx-proxy:
    ports:
      - "80:80"    # Только proxy опубликован

  zerotier-sidecar:
    expose:
      - "8080"     # Только в Docker сети
    networks:
      - proxy_network  # ⚠️ Должна быть та же сеть что у proxy
```

### Сценарии использования

**1. Публикация staging сервера**
```bash
# Публичный доступ к staging окружению
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443
```

**2. Публикация API шлюза**
```bash
# Публичный доступ к API
GATEWAY_MODE=true
PORT_FORWARD=8080:10.147.20.20:8080
ALLOWED_SOURCES=203.0.113.0/24  # Ограничение известными IP
```

**3. Удалённые сервисы через FORCE_ZEROTIER_ROUTES**
```bash
# Доступ к сети за ZeroTier роутером
GATEWAY_MODE=true
FORCE_ZEROTIER_ROUTES=192.168.1.0/24:10.147.20.50
PORT_FORWARD=8080:192.168.1.10:80,8081:192.168.1.20:80
```

---

## 🔄 Hybrid режим

**Назначение**: Комбинирование Backend и Gateway режимов одновременно.

**Как работает**:
1. Приём трафика из интернета И ZeroTier
2. Проброс в Docker контейнеры И ZeroTier сервисы
3. Гибкая двунаправленная маршрутизация

**Ключевые особенности**:
- ✅ Одновременно удалённый доступ и публичная публикация
- ✅ Смешивание Docker и ZeroTier назначений
- ✅ Доступно только в v2.x (тег `:gateway`)

> **⚠️ ВАЖНО - Текущая конфигурация**:
>
> В текущей версии (v2.0.x) используйте переменную **`PORT_FORWARD`** для всех правил проброса портов в Hybrid режиме.
>
> Переменные `BACKEND_FORWARD` и `GATEWAY_FORWARD`, упомянутые в некоторых примерах - это **планируемый функционал** для будущих версий.
>
> **Сейчас**: Объединяйте все правила в `PORT_FORWARD=8080:web:80,80:10.147.20.5:80` - sidecar автоматически определяет направление по IP адресу.

### Конфигурация

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # требуется v2.x
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    networks:
      - app_network
    ports:
      - "80:80"      # Для Gateway назначений
      - "443:443"
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

  # Локальное приложение (Backend назначение)
  web:
    image: nginx:alpine
    networks:
      - app_network

networks:
  app_network:
```

**.env**:
```bash
ZT_NETWORK=your_zerotier_network_id
GATEWAY_MODE=true  # Включить Hybrid режим

# Смешивание Backend (Docker) и Gateway (ZeroTier) назначений
# Sidecar автоматически определяет: Docker сеть vs ZeroTier IP
PORT_FORWARD=8080:web:80,80:10.147.20.10:80,443:10.147.20.10:443

# Опционально: IP фильтрация для Gateway трафика
ALLOWED_SOURCES=203.0.113.0/24
```

**Как sidecar определяет направление**:
- `web` (имя контейнера) → Docker сеть → Backend режим
- `10.147.20.10` (ZeroTier IP) → ZeroTier сеть → Gateway режим

**Требования к портам**:
- Backend порты (8080 → web:80): публикация НЕ нужна
- Gateway порты (80, 443): ДОЛЖНЫ быть опубликованы в `ports:`

### Сценарии использования

**1. Dev инструменты + Production сайт**
```bash
# Приватные dev инструменты (Backend) + публичный сайт (Gateway)
GATEWAY_MODE=true
PORT_FORWARD=3000:dev-api:3000,5432:dev-db:5432,80:10.147.20.50:80,443:10.147.20.50:443
ALLOWED_SOURCES=0.0.0.0/0  # Публичный доступ только к 80/443
```

**2. Смешанная инфраструктура**
```bash
# Локальные Docker сервисы + удалённые ZeroTier сервисы
GATEWAY_MODE=true
PORT_FORWARD=8080:local-web:80,8081:local-api:3000,80:10.147.20.10:80
```

**3. Многолокационный доступ**
```bash
# Офисная сеть + облачные сервисы
GATEWAY_MODE=true
FORCE_ZEROTIER_ROUTES=192.168.10.0/24:10.147.20.10
PORT_FORWARD=8001:192.168.10.5:80,8002:10.147.20.20:8080,8003:local-app:80
```

---

## 🎯 Выбор правильного режима

| Сценарий | Рекомендуемый режим |
|----------|---------------------|
| Доступ к домашним сервисам удалённо | **Backend** |
| Публикация ZeroTier сервиса в интернет | **Gateway** |
| Среда разработки | **Backend** или **Hybrid** |
| Production с публичными + приватными сервисами | **Hybrid** |
| За reverse proxy | **Gateway** с `expose:` |
| Несколько удалённых локаций | **Backend** или **Hybrid** |

---

## 📚 Связанная документация

- **[Configuration](Configuration.ru)** - Все переменные окружения
- **[Best Practices](Configuration.ru#-максимальная-безопасность-best-practice)** - Безопасность и архитектура
- **[FORCE_ZEROTIER_ROUTES](Configuration.ru#force_zerotier_routes-)** - Продвинутая маршрутизация
- **[Quick Start](Quick-Start-Guide.ru)** - Быстрый старт
- **[Troubleshooting](Troubleshooting.ru)** - Решение проблем
- **[FAQ](FAQ.ru)** - Часто задаваемые вопросы

---

**Нужна помощь?** Посмотрите [FAQ](FAQ.ru) или создайте issue на [GitHub](https://github.com/alexbic/zerotier-sidecar/issues).
