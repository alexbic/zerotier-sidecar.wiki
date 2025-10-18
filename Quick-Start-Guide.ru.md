# 🚀 Быстрый старт

**🌐 Язык**: [English](Quick-Start-Guide) | **Русский**

Настройте ZeroTier Sidecar за 5 минут и получите безопасный удалённый доступ к вашим Docker контейнерам.

## 📋 Предварительные требования

Перед началом убедитесь, что у вас есть:

- ✅ **Docker** установлен (версия 20.10+)
- ✅ **Docker Compose** установлен (версия 1.29+)
- ✅ **ZeroTier аккаунт** - [Зарегистрироваться](https://my.zerotier.com/)
- ✅ **ZeroTier сеть** - Создана и получен Network ID
- ✅ **Запущенные контейнеры** - Сервисы, к которым нужен доступ

### Получение ZeroTier Network ID

1. Перейдите на [my.zerotier.com](https://my.zerotier.com/)
2. Войдите или зарегистрируйтесь
3. Нажмите **"Create A Network"**
4. Скопируйте **16-значный Network ID** (например, `1234567890abcdef`)

## 🎯 Выбор версии

ZeroTier Sidecar имеет две версии:

| Версия | Docker тег | Режимы | Рекомендуется для |
|--------|-----------|--------|-------------------|
| **v1.x** | `:latest` | Backend только | Простой удалённый доступ |
| **v2.x** | `:gateway` | Backend + Gateway + Hybrid | Новые проекты, максимальная гибкость |

**Рекомендация**: Используйте `:gateway` для максимальной гибкости, даже если сейчас нужен только Backend режим.

## ⚡ Установка (Backend режим)

Самый распространённый случай - удалённый доступ к Docker контейнерам.

### Шаг 1: Создайте директорию проекта

```bash
mkdir zerotier-sidecar
cd zerotier-sidecar
```

### Шаг 2: Создайте .env файл

```bash
cat > .env << 'EOF'
# ZeroTier Network ID (16 символов)
ZT_NETWORK=1234567890abcdef

# Проброс портов: EXTERNAL_PORT:CONTAINER_NAME:CONTAINER_PORT
PORT_FORWARD=80:nginx:80,3000:app:3000,5432:postgres:5432
EOF
```

**Замените**:
- `1234567890abcdef` - на ваш реальный Network ID
- `nginx:80`, `app:3000` - на имена и порты ваших контейнеров

### Шаг 3: Создайте docker-compose.yml

```bash
cat > docker-compose.yml << 'EOF'
version: "3.8"

services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # v2.x для гибкости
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

  # Пример сервиса (замените на ваши)
  nginx:
    image: nginx:alpine
    networks:
      - app_network

  app:
    image: node:18-alpine
    command: npm start
    networks:
      - app_network

networks:
  app_network:
    name: my_app_network
EOF
```

### Шаг 4: Запустите контейнеры

```bash
docker-compose up -d
```

### Шаг 5: Авторизуйте устройство

1. Откройте [my.zerotier.com](https://my.zerotier.com/)
2. Выберите вашу сеть
3. Прокрутите до секции **"Members"**
4. Найдите ваше устройство (недавно подключившееся)
5. Поставьте галочку **"Auth"**
6. Подождите 10-30 секунд для получения IP

### Шаг 6: Получите ZeroTier IP

```bash
docker exec zerotier-sidecar zerotier-cli listnetworks
```

**Пример вывода**:
```
200 listnetworks <nwid> <name> <mac> <status> <type> <dev> <ZT assigned ips>
200 listnetworks 1234567890abcdef my-network aa:bb:cc:dd:ee:ff OK PRIVATE zt0 10.147.20.5/24
```

Ваш ZeroTier IP: **10.147.20.5**

### Шаг 7: Проверьте доступ

С любого устройства в ZeroTier сети:

```bash
# Веб-сервер
curl http://10.147.20.5:80

# Приложение
curl http://10.147.20.5:3000

# База данных
psql -h 10.147.20.5 -p 5432 -U postgres
```

🎉 **Готово!** Теперь у вас есть безопасный удалённый доступ к контейнерам.

## 🌉 Gateway режим (опционально)

Если нужно опубликовать ZeroTier сервисы в интернет:

**.env**:
```bash
ZT_NETWORK=1234567890abcdef
GATEWAY_MODE=true

# Публикация ZeroTier сервисов: PUBLIC_PORT:ZEROTIER_IP:SERVICE_PORT
PORT_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443
```

**docker-compose.yml**:
```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # Обязательно v2.x!
    ports:
      - "80:80"     # Открываем порты в интернет
      - "443:443"
    # ... остальная конфигурация
```

См. [Gateway режим](Gateway-Mode.ru) для деталей.

## 📝 Частые конфигурации

### Веб-приложение

```bash
# .env
ZT_NETWORK=your_network_id
PORT_FORWARD=80:nginx:80,443:nginx:443,3000:api:3000
```

### База данных и SSH

```bash
# .env
ZT_NETWORK=your_network_id
PORT_FORWARD=22:ssh-server:22,5432:postgres:5432,3306:mysql:3306
```

### Домашняя лаборатория

```bash
# .env
ZT_NETWORK=your_network_id
PORT_FORWARD=22:ssh:22,8080:portainer:9000,3000:grafana:3000,9090:prometheus:9090
```

### Множественные сети

```bash
# .env
ZT_NETWORK=network1_id,network2_id,network3_id
PORT_FORWARD=80:web:80
```

## 🔧 Проверка работы

### Проверьте статус контейнера

```bash
docker ps | grep zerotier-sidecar
```

**Ожидаемый вывод**: Контейнер в статусе `Up`

### Проверьте ZeroTier подключение

```bash
docker exec zerotier-sidecar zerotier-cli status
```

**Ожидаемый вывод**: `200 info <node_id> ONLINE`

### Проверьте членство в сети

```bash
docker exec zerotier-sidecar zerotier-cli listnetworks
```

**Ожидаемый вывод**: Статус `OK`, тип `PRIVATE`, назначенный IP

### Посмотрите логи

```bash
docker logs zerotier-sidecar
```

**Ожидаемые сообщения**:
```
✅ Joined ZeroTier network: 1234567890abcdef
✅ Port forwarding: 80 → nginx:80 (172.18.0.5)
✅ Port forwarding: 3000 → app:3000 (172.18.0.6)
```

### Проверьте проброс портов

```bash
# Изнутри sidecar контейнера
docker exec zerotier-sidecar curl http://nginx:80
docker exec zerotier-sidecar curl http://app:3000
```

## 🐛 Решение базовых проблем

### Контейнер не запускается

**Проблема**: Контейнер постоянно перезагружается

**Решение**:
```bash
# Проверьте логи
docker logs zerotier-sidecar

# Убедитесь что ZT_NETWORK установлен
grep ZT_NETWORK .env

# Проверьте привилегии и устройство
docker-compose config
```

### Не могу подключиться к сервисам

**Проблема**: Порты недоступны с ZeroTier сети

**Решение**:
```bash
# 1. Проверьте авторизацию на my.zerotier.com
# 2. Проверьте что контейнеры в одной сети
docker network inspect my_app_network

# 3. Проверьте проброс портов в логах
docker logs zerotier-sidecar | grep "Port forwarding"

# 4. Проверьте локально
docker exec zerotier-sidecar ping nginx
docker exec zerotier-sidecar curl http://nginx:80
```

### Имя контейнера не резолвится

**Проблема**: `nslookup nginx` не работает

**Решение**:
```bash
# Используйте IP адрес вместо имени
docker inspect nginx | grep IPAddress

# В .env используйте IP
PORT_FORWARD=80:172.18.0.5:80
```

## 💡 Про-советы

### 1. Сохранение ZeroTier identity

Используйте volume для сохранения identity между перезапусками:

```yaml
volumes:
  - ./sidecar-data:/var/lib/zerotier-one  # IP сохраняется
```

### 2. Множественные правила проброса

Разделяйте правила запятыми:

```bash
PORT_FORWARD=80:web:80,443:web:443,22:ssh:22,5432:db:5432
```

### 3. Разные сети для разных сервисов

```yaml
services:
  zerotier-sidecar:
    networks:
      - frontend_net
      - backend_net
      - db_net
```

### 4. Используйте переменные окружения

```yaml
services:
  zerotier-sidecar:
    environment:
      - ZT_NETWORK=${ZT_NETWORK}
      - PORT_FORWARD=${PORT_FORWARD}
```

### 5. Автоматический restart

```yaml
services:
  zerotier-sidecar:
    restart: unless-stopped  # Автоматический перезапуск
```

## 📚 Что дальше?

Теперь, когда базовая настройка работает:

### Изучите режимы работы
- **[Backend Mode](Backend-Mode.ru)** - Подробные примеры удалённого доступа
- **[Gateway Mode](Gateway-Mode.ru)** - Публикация в интернет
- **[Hybrid Mode](Hybrid-Mode.ru)** - Оба направления

### Углубитесь в конфигурацию
- **[Configuration](Configuration.ru)** - Все параметры настройки
- **[Troubleshooting](Troubleshooting.ru)** - Решение сложных проблем
- **[FAQ](FAQ.ru)** - Часто задаваемые вопросы

### Продвинутые темы
- Множественные ZeroTier сети
- Настройка безопасности
- Мониторинг и логирование
- Интеграция с CI/CD

## 🔗 Полезные ссылки

- **Главная**: [Home](Home.ru)
- **GitHub**: [alexbic/zerotier-sidecar](https://github.com/alexbic/zerotier-sidecar)
- **Docker Hub**: [alexbic/zerotier-sidecar](https://hub.docker.com/r/alexbic/zerotier-sidecar)
- **ZeroTier Central**: [my.zerotier.com](https://my.zerotier.com/)

---

**Нужна помощь?** См. [Troubleshooting](Troubleshooting.ru) или откройте [issue на GitHub](https://github.com/alexbic/zerotier-sidecar/issues).
