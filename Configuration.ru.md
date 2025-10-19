# ⚙️ Справочник конфигурации

**🌐 Язык**: [English](Configuration) | **Русский**

Полное руководство по всем параметрам конфигурации ZeroTier Sidecar.

## 📋 Переменные окружения

### Обязательные параметры

#### `ZT_NETWORK`

ID ZeroTier сети для подключения.

**Формат**: 16-символьная hex строка
**Пример**: `ZT_NETWORK=1234567890abcdef`
**Множественные сети**: `ZT_NETWORK=network1_id,network2_id,network3_id`

**Как получить**:
1. Перейдите на [my.zerotier.com](https://my.zerotier.com/)
2. Создайте или выберите сеть
3. Скопируйте Network ID

#### `PORT_FORWARD`

Правила проброса портов.

**Формат**: `EXTERNAL_PORT:TARGET:TARGET_PORT[,...]`

**Backend режим** (имена контейнеров):
```bash
PORT_FORWARD=80:nginx:80,3000:app:3000,5432:postgres:5432
```

**Gateway режим** (ZeroTier IP):
```bash
PORT_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443
```

**Hybrid режим** (оба варианта):
```bash
PORT_FORWARD=8080:nginx:80,80:10.147.20.5:80
```

### Опциональные параметры

#### `GATEWAY_MODE`

Включает Gateway режим (v2.x только).

**Значения**: `true` или `false`
**По умолчанию**: `false`
**Пример**: `GATEWAY_MODE=true`

**Требуется для**:
- Публикация ZeroTier сервисов в интернет
- Hybrid режим

#### `BACKEND_FORWARD` 🚧

> **⚠️ ПЛАНИРУЕМЫЙ ФУНКЦИОНАЛ**: Эта переменная будет добавлена в будущих версиях.
> **Сейчас используйте**: `PORT_FORWARD` для всех режимов (Backend, Gateway, Hybrid).

Правила Backend режима (альтернатива PORT_FORWARD в Hybrid режиме).

**Формат**: `EXTERNAL_PORT:CONTAINER:PORT[,...]`
**Пример**:
```bash
BACKEND_FORWARD=8080:web:80,8081:api:3000
```

**Использовать когда**: Hybrid режим с разделением Backend/Gateway конфигурации.

#### `GATEWAY_FORWARD` 🚧

> **⚠️ ПЛАНИРУЕМЫЙ ФУНКЦИОНАЛ**: Эта переменная будет добавлена в будущих версиях.
> **Сейчас используйте**: `PORT_FORWARD` для всех режимов (Backend, Gateway, Hybrid).

Правила Gateway режима (альтернатива PORT_FORWARD в Hybrid режиме).

**Формат**: `EXTERNAL_PORT:ZEROTIER_IP:PORT[,...]`
**Пример**:
```bash
GATEWAY_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443
```

**Использовать когда**: Hybrid режим с разделением Backend/Gateway конфигурации.

#### `ALLOWED_SOURCES`

Ограничение доступа по IP (Gateway режим).

**Формат**: Список IP/CIDR, разделённых запятыми
**Пример**:
```bash
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50/32
```

**Применение**: Только для Gateway режима (трафик из интернета).

#### `FORCE_ZEROTIER_ROUTES` 🔥

Маршрутизация к сетям за ZeroTier роутерами.

**Формат**: `СЕТЬ:ШЛЮЗ` (одна или несколько пар, разделённых запятыми)

```bash
# Одна сеть через ZeroTier шлюз
FORCE_ZEROTIER_ROUTES=192.168.1.0/24:10.147.20.50

# Несколько сетей через разные шлюзы
FORCE_ZEROTIER_ROUTES=192.168.1.0/24:10.147.20.50,10.0.0.0/16:10.147.20.100
```

**Как работает**:
1. У вас есть ZeroTier устройство (например, роутер с IP `10.147.20.50`)
2. Это устройство имеет доступ к локальной сети (например, `192.168.1.0/24`)
3. На этом устройстве включен IP forwarding
4. Вы указываете маршрут: трафик к `192.168.1.0/24` должен идти через `10.147.20.50`
5. Теперь в `PORT_FORWARD` можете использовать адреса из `192.168.1.0/24`

**Когда использовать**:
- ✅ Доступ к офисным/домашним сетям за ZeroTier роутерами
- ✅ Несколько удалённых локаций с разными шлюзами
- ✅ Сложные сетевые топологии с ZeroTier
- ✅ Доступ к устройствам не подключённым напрямую к ZeroTier

**Примеры сценариев**:

**Сценарий 1**: Доступ к корпоративной сети за ZeroTier роутером
```bash
# В офисе стоит роутер с ZeroTier (10.147.20.50) и локальной сетью 192.168.1.0/24
# Нужно пробросить порты к серверам в локальной сети офиса
ZT_NETWORK=your_network_id
FORCE_ZEROTIER_ROUTES=192.168.1.0/24:10.147.20.50
PORT_FORWARD=8080:192.168.1.10:80,8081:192.168.1.20:80,8082:192.168.1.30:3000
```

**Сценарий 2**: Несколько офисов с разными ZeroTier роутерами
```bash
# Офис 1: роутер 10.147.20.10, сеть 192.168.10.0/24
# Офис 2: роутер 10.147.20.20, сеть 192.168.20.0/24
ZT_NETWORK=your_network_id
FORCE_ZEROTIER_ROUTES=192.168.10.0/24:10.147.20.10,192.168.20.0/24:10.147.20.20
PORT_FORWARD=8001:192.168.10.5:80,8002:192.168.20.5:80
```

**Сценарий 3**: Домашняя сеть за ZeroTier на Raspberry Pi
```bash
# Raspberry Pi с ZeroTier (10.147.20.100) маршрутизирует домашнюю сеть 10.0.0.0/16
# Доступ к NAS, IoT устройствам, камерам
ZT_NETWORK=your_network_id
FORCE_ZEROTIER_ROUTES=10.0.0.0/16:10.147.20.100
PORT_FORWARD=8883:10.0.0.50:873,8080:10.0.0.51:80,9000:10.0.0.52:9000
```

**Требования для ZeroTier роутера**:
- Устройство подключено к ZeroTier сети (имеет ZeroTier IP)
- Устройство имеет доступ к локальной сети
- IP forwarding включен: `sysctl -w net.ipv4.ip_forward=1`
- Firewall разрешает forwarding между интерфейсами

**Настройка IP forwarding на роутере** (Linux):
```bash
# Временно включить
sudo sysctl -w net.ipv4.ip_forward=1

# Постоянно (в /etc/sysctl.conf)
net.ipv4.ip_forward=1
```

## 🐳 Docker конфигурация

### Обязательные настройки

#### Привилегированный режим

```yaml
services:
  zerotier-sidecar:
    privileged: true  # ОБЯЗАТЕЛЬНО
```

**Зачем**: ZeroTier нужен доступ к сетевым устройствам и routing таблицам.

#### Устройство TUN

```yaml
services:
  zerotier-sidecar:
    devices:
      - /dev/net/tun:/dev/net/tun  # ОБЯЗАТЕЛЬНО
```

**Зачем**: ZeroTier создаёт виртуальный сетевой интерфейс.

#### Capabilities

```yaml
services:
  zerotier-sidecar:
    cap_add:
      - NET_ADMIN   # Управление сетью
      - SYS_ADMIN   # Системное администрирование
```

**Зачем**: Необходимы для настройки маршрутизации.

#### Volume для данных

```yaml
services:
  zerotier-sidecar:
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one  # Сохранение identity
```

**Зачем**: Сохранение ZeroTier identity и IP между перезапусками.

### Gateway режим: Публикация портов

```yaml
services:
  zerotier-sidecar:
    ports:
      - "80:80"
      - "443:443"
      - "8080:8080"
```

**Когда нужно**: Только для Gateway режима.
**Backend режим**: Публикация портов НЕ требуется.

### Сети Docker

#### Простая конфигурация

```yaml
services:
  zerotier-sidecar:
    networks:
      - app_network

  web:
    networks:
      - app_network  # Та же сеть

networks:
  app_network:
    name: my_app_network
```

#### Множественные сети

```yaml
services:
  zerotier-sidecar:
    networks:
      - frontend_net
      - backend_net
      - db_net

  web:
    networks:
      - frontend_net

  api:
    networks:
      - backend_net

  postgres:
    networks:
      - db_net
```

## 📝 Конфигурация по режимам

### Backend режим (v1.x или v2.x)

**Минимальная конфигурация**:

```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:latest  # v1.x
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    networks:
      - app_network
    environment:
      - ZT_NETWORK=your_network_id
      - PORT_FORWARD=80:nginx:80,3000:app:3000
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

networks:
  app_network:
    name: my_app_network
```

**.env файл**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=80:nginx:80,3000:app:3000,5432:postgres:5432
```

### Gateway режим (v2.x)

**Минимальная конфигурация**:

```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # v2.x ОБЯЗАТЕЛЬНО
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    ports:
      - "80:80"      # Публикация портов
      - "443:443"
    environment:
      - ZT_NETWORK=your_network_id
      - GATEWAY_MODE=true              # ОБЯЗАТЕЛЬНО
      - PORT_FORWARD=80:10.147.20.5:80
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN
```

**.env файл**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.5:80,443:10.147.20.5:443

# Опционально: ограничение по IP
ALLOWED_SOURCES=203.0.113.0/24
```

### Hybrid режим (v2.x)

**Вариант 1: Одна переменная**:

```yaml
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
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
      - app_network
    environment:
      - ZT_NETWORK=your_network_id
      - GATEWAY_MODE=true
      - PORT_FORWARD=8080:web:80,80:10.147.20.5:80
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN
```

**.env файл**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Имена контейнеров → Backend
# ZeroTier IP → Gateway
PORT_FORWARD=8080:nginx:80,3000:app:3000,80:10.147.20.5:80,443:10.147.20.5:443
```

**Вариант 2: Раздельные переменные** (рекомендуется):

**.env файл**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Примечание: В v2.0.x используйте PORT_FORWARD для всех правил
# Backend (имена контейнеров) + Gateway (ZeroTier IP) в одной переменной
PORT_FORWARD=8080:nginx:80,8081:api:3000,80:10.147.20.5:80,443:10.147.20.5:443
```

## 🔐 Безопасность

### Ограничение доступа по IP

**Gateway режим**:
```bash
# Разрешить только определённые IP
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50/32
```

### Изоляция сетей

```yaml
services:
  zerotier-sidecar:
    networks:
      - public_net    # Gateway targets
      - private_net   # Backend targets

  public-web:
    networks:
      - public_net

  private-db:
    networks:
      - private_net   # Недоступно из Gateway

networks:
  public_net:
    name: public_network
  private_net:
    name: private_network
    internal: true    # Полностью изолированная
```

### ⭐ Максимальная безопасность (Best Practice)

**Рекомендуемая архитектура** для production:

```
Internet → Reverse Proxy → zerotier-sidecar → ZeroTier Network → Remote Services
        (единственная      (не публикует         (encrypted)      (изолированы)
         точка входа)       порты наружу)
```

**Ключевые принципы**:
1. ✅ **Reverse proxy** (nginx/traefik) - единственная точка входа из интернета
2. ✅ **zerotier-sidecar** - НЕ публикует порты, только `expose:` для proxy
3. ✅ **Sidecar на двух сетях** (если есть локальные сервисы):
   - `proxy_network` - для взаимодействия с proxy
   - `services_network` - для взаимодействия с локальными Docker сервисами (опционально)
4. ✅ **Сервисы** могут быть:
   - В **ZeroTier сети** (удалённые сервисы с ZeroTier клиентом)
   - За **ZeroTier шлюзом** (через `FORCE_ZEROTIER_ROUTES`)
   - В **services_network** (локальные Docker контейнеры на том же сервере)
5. ✅ **PORT_FORWARD** - указывает на ZeroTier адреса ИЛИ имена Docker контейнеров

**docker-compose.yml**:
```yaml
services:
  # Reverse Proxy - единственный публичный сервис
  nginx-proxy:
    image: nginx:alpine
    ports:
      - "80:80"      # Единственный публичный порт
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    networks:
      - proxy_network
    depends_on:
      - zerotier-sidecar

  # ZeroTier Sidecar - БЕЗ публичных портов
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    container_name: zerotier-sidecar
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    networks:
      - proxy_network     # Для взаимодействия с nginx
      - services_network  # Для локальных Docker сервисов (если есть)
    expose:
      - "8080"  # Доступно только в proxy_network
      - "8443"
      - "8001"  # Для локальных сервисов в services_network
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

  # Пример локального сервиса (опционально)
  # local-app:
  #   image: nginx:alpine
  #   networks:
  #     - services_network  # НЕТ в proxy_network - изолирован от интернета
  #   # Порты НЕ публикуются - доступ только через sidecar

networks:
  proxy_network:
    name: proxy_network
    driver: bridge
  services_network:
    name: services_network
    driver: bridge
    internal: false  # Или true для полной изоляции
```

**.env**:
```bash
ZT_NETWORK=your_zerotier_network_id
GATEWAY_MODE=true

# Проброс портов к удалённым ZeroTier сервисам
# 8080/8443 - локальные порты sidecar для proxy (nginx обращается сюда)
# 10.147.20.10 - удалённый ZeroTier сервис
PORT_FORWARD=8080:10.147.20.10:80,8443:10.147.20.10:443

# Опционально: локальные Docker сервисы (в services_network)
# 8001 - локальный порт sidecar
# local-app - имя контейнера в services_network
# PORT_FORWARD=8080:10.147.20.10:80,8443:10.147.20.10:443,8001:local-app:80

# Опционально: сервисы за ZeroTier шлюзом
# FORCE_ZEROTIER_ROUTES=192.168.1.0/24:10.147.20.50
# PORT_FORWARD=8002:192.168.1.10:80

# Опционально: ограничение по IP
# ALLOWED_SOURCES=your_office_ip/32
```

**nginx.conf** (пример):
```nginx
upstream backend {
    server zerotier-sidecar:8080;  # Обращение по имени контейнера
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**Преимущества этой архитектуры**:
- 🔒 **Максимальная безопасность**: только nginx доступен из интернета
- 🔒 **Изоляция**: zerotier-sidecar не имеет прямого доступа из интернета
- 🔒 **Сервисы защищены**: все сервисы за ZeroTier (на удалённых серверах/сетях)
- 🔒 **Единая точка входа**: весь трафик через reverse proxy с SSL/WAF
- 🔧 **Гибкость**: легко добавлять новые сервисы через ZeroTier
- 📊 **Мониторинг**: централизованное логирование в nginx

**Как работает**:
1. Интернет клиент → nginx:80/443
2. nginx проксирует → zerotier-sidecar:8080 (по Docker сети)
3. zerotier-sidecar пробрасывает → 10.147.20.10:80 (через ZeroTier)
4. Удалённый сервис обрабатывает запрос

**Где могут находиться сервисы**:
- 📍 **Удалённые с ZeroTier**: на другом физическом сервере с ZeroTier клиентом
- 📍 **Удалённый sidecar (цепочка)**: другой zerotier-sidecar в Hybrid режиме (Backend+Gateway)
- 📍 **За ZeroTier шлюзом**: в локальной сети (офис/дом) за роутером с ZeroTier + `FORCE_ZEROTIER_ROUTES`
- 📍 **Локальные Docker**: в `services_network` на том же сервере (опционально)
- 📍 **В облаке**: облачные сервисы с установленным ZeroTier клиентом

**Преимущество локальных Docker сервисов в `services_network`**:
- Они изолированы от интернета (не в `proxy_network`)
- Доступны sidecar по имени контейнера (удобнее чем IP)
- НЕ требуют ZeroTier клиента на каждом сервисе
- Все сервисы на одном сервере, управляемые через один docker-compose.yml

**⚡ Advanced: Цепочка sidecar'ов**

Можно выстраивать цепочки из нескольких sidecar'ов:

```
Internet → nginx → sidecar-1 → ZeroTier → sidecar-2 → local services + ZeroTier
          (Server A)  (Gateway)            (Server B)  (Hybrid режим)
```

**Sidecar-1** (Server A - точка входа):
- Режим: **Gateway**
- Роль: Принимает трафик из интернета, отправляет в ZeroTier
- `PORT_FORWARD=8080:10.147.20.100:8080` (к sidecar-2)

**Sidecar-2** (Server B - распределитель):
- Режим: **Hybrid** (Backend + Gateway)
- Роль Backend: Принимает от sidecar-1 из ZeroTier
- Роль Gateway: Пробрасывает дальше к другим ZeroTier сервисам
- `PORT_FORWARD=8080:local-app:80,8081:10.147.20.50:80`

**Применение**:
- Многоуровневая инфраструктура с несколькими серверами
- Распределение нагрузки между серверами
- Иерархическая сетевая топология (main server → branch servers)

### Минимальные привилегии

Используйте capabilities вместо полного privileged режима (если возможно):

```yaml
services:
  zerotier-sidecar:
    # privileged: true  # Избегайте если возможно
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN
      - NET_RAW
    devices:
      - /dev/net/tun:/dev/net/tun
```

**Примечание**: ZeroTier обычно требует `privileged: true`.

### Secrets management

Используйте Docker secrets для чувствительных данных:

```yaml
services:
  zerotier-sidecar:
    secrets:
      - zt_network_id

secrets:
  zt_network_id:
    file: ./secrets/network_id.txt
```

## 📊 Полная таблица параметров

| Параметр | Тип | Режим | По умолчанию | Описание |
|----------|-----|-------|--------------|----------|
| `ZT_NETWORK` | Обязательный | Все | - | ZeroTier Network ID |
| `PORT_FORWARD` | Обязательный | Все | - | Правила проброса портов |
| `GATEWAY_MODE` | Опциональный | v2.x | `false` | Включить Gateway режим |
| `BACKEND_FORWARD` 🚧 | Планируется | v2.x Hybrid | - | Backend правила (планируется) |
| `GATEWAY_FORWARD` 🚧 | Планируется | v2.x Hybrid | - | Gateway правила (планируется) |
| `ALLOWED_SOURCES` | Опциональный | Gateway | - | IP фильтрация |
| `FORCE_ZEROTIER_ROUTES` 🔥 | Опциональный | v2.x | - | Принудительная маршрутизация ZeroTier |

**Примечание**: В текущей версии (v2.0.x) используйте `PORT_FORWARD` для всех режимов. `BACKEND_FORWARD` и `GATEWAY_FORWARD` - планируемый функционал.

### Docker параметры

| Параметр | Обязательный | Описание |
|----------|--------------|----------|
| `privileged: true` | ✅ Да | Доступ к сетевым устройствам |
| `devices: /dev/net/tun` | ✅ Да | TUN устройство для VPN |
| `cap_add: NET_ADMIN` | ✅ Да | Управление сетью |
| `cap_add: SYS_ADMIN` | ✅ Да | Системное администрирование |
| `volumes` | ⚠️ Рекомендуется | Сохранение identity |
| `networks` | ⚠️ Рекомендуется | Связь с контейнерами |
| `ports` | ❌ Gateway только | Публикация портов |
| `restart` | ⚠️ Рекомендуется | Автоматический перезапуск |

## 💡 Примеры конфигураций

### 1. Простой веб-сервер

```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:latest
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    networks:
      - web_net
    environment:
      - ZT_NETWORK=${ZT_NETWORK}
      - PORT_FORWARD=80:nginx:80,443:nginx:443
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

  nginx:
    image: nginx:alpine
    networks:
      - web_net

networks:
  web_net:
```

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
```

### 2. Веб-стек (Web + API + DB)

```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    networks:
      - frontend
      - backend
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

  nginx:
    image: nginx:alpine
    networks:
      - frontend

  api:
    image: node:18
    networks:
      - frontend
      - backend

  postgres:
    image: postgres:15
    networks:
      - backend  # Изолирована от frontend

networks:
  frontend:
  backend:
    internal: true  # Нет доступа извне
```

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
PORT_FORWARD=80:nginx:80,3000:api:3000,5432:postgres:5432
```

### 3. Публичный Gateway

```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
    privileged: true
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./sidecar-data:/var/lib/zerotier-one
    ports:
      - "80:80"
      - "443:443"
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN
```

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443

# Разрешить только корпоративную сеть
ALLOWED_SOURCES=203.0.113.0/24
```

### 4. Множественные ZeroTier сети

```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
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
```

**.env**:
```bash
# Три разные сети
ZT_NETWORK=1111111111111111,2222222222222222,3333333333333333

# Проброс на сервисы в разных сетях
PORT_FORWARD=80:web:80,8080:10.147.20.5:80,9000:172.28.30.10:8080
```

### 5. Полная Hybrid конфигурация

```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway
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
      - dev_net
      - prod_net
    env_file:
      - .env
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

  # Dev сервисы (Backend доступ)
  dev-api:
    image: myapi:dev
    networks:
      - dev_net

  dev-db:
    image: postgres:15
    networks:
      - dev_net

networks:
  dev_net:
    name: development_network
  prod_net:
    name: production_network
```

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Примечание: В v2.0.x используйте PORT_FORWARD для всех правил
# Backend: Dev инструменты (только ZeroTier доступ)
# Gateway: Production сайт (публичный доступ)
PORT_FORWARD=3000:dev-api:3000,5432:dev-db:5432,80:10.147.20.50:80,443:10.147.20.50:443

# Ограничение публичного доступа
ALLOWED_SOURCES=0.0.0.0/0  # Весь интернет (или укажите конкретные IP)
```

## 🎯 Рекомендации по конфигурации

### 1. Используйте .env файл

```yaml
services:
  zerotier-sidecar:
    env_file:
      - .env  # Вместо прямого environment
```

**Преимущества**:
- Легче управлять
- Безопаснее (можно добавить в .gitignore)
- Проще менять между окружениями

### 2. Именование сетей

```yaml
networks:
  app_network:
    name: my_app_network  # Явное имя
```

**Зачем**: Избежать автогенерированных имён типа `projectname_app_network`.

### 3. Health checks

```yaml
services:
  zerotier-sidecar:
    healthcheck:
      test: ["CMD", "zerotier-cli", "status"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

### 4. Логирование

```yaml
services:
  zerotier-sidecar:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### 5. Resource limits

```yaml
services:
  zerotier-sidecar:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 256M
        reservations:
          memory: 128M
```

## 📚 См. также

- **[Quick Start Guide](Quick-Start-Guide.ru)** - Быстрая настройка
- **[Backend Mode](Backend-Mode.ru)** - Примеры Backend режима
- **[Gateway Mode](Gateway-Mode.ru)** - Примеры Gateway режима
- **[Hybrid Mode](Hybrid-Mode.ru)** - Примеры Hybrid режима
- **[Troubleshooting](Troubleshooting.ru)** - Решение проблем

---

**Нужна помощь?** См. [FAQ](FAQ.ru) или откройте [issue](https://github.com/alexbic/zerotier-sidecar/issues).
