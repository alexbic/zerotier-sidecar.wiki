# 🔧 Руководство по устранению проблем

**🌐 Язык**: [English](Troubleshooting) | **Русский**

Решения частых проблем с ZeroTier Sidecar.

## 🚨 Общие шаги отладки

Перед углублением в специфические проблемы, всегда выполняйте эти базовые проверки:

### 1. Проверка статуса контейнера

```bash
docker ps -a | grep zerotier-sidecar
```

**Ожидается**: `Up` статус, не `Restarting` или `Exited`

### 2. Просмотр логов

```bash
docker logs zerotier-sidecar
```

**Ищите**:
- ✅ `Joined ZeroTier network`
- ✅ `Port forwarding: X → Y`
- ❌ Сообщения об ошибках

### 3. Проверка ZeroTier статуса

```bash
docker exec zerotier-sidecar zerotier-cli status
```

**Ожидается**: `200 info <node_id> ONLINE`

### 4. Проверка членства в сети

```bash
docker exec zerotier-sidecar zerotier-cli listnetworks
```

**Ожидается**:
- Статус: `OK`
- Тип: `PRIVATE`
- Назначенный IP

### 5. Проверка Docker сети

```bash
docker network inspect <network_name>
```

**Проверьте**: Sidecar и целевые контейнеры в одной сети

## 🔴 Частые проблемы

### Проблема 1: Контейнер постоянно перезагружается

**Симптомы**:
```bash
docker ps -a
# Показывает: Restarting (1) X seconds ago
```

**Причина 1: Отсутствует ZT_NETWORK**

```bash
# Проверка
docker logs zerotier-sidecar

# Решение
echo "ZT_NETWORK=your_network_id" >> .env
docker-compose up -d
```

**Причина 2: Нет доступа к /dev/net/tun**

```yaml
# Добавьте в docker-compose.yml
devices:
  - /dev/net/tun:/dev/net/tun  # ОБЯЗАТЕЛЬНО!
```

**Причина 3: Не хватает привилегий**

```yaml
# Добавьте в docker-compose.yml
privileged: true  # ОБЯЗАТЕЛЬНО!
cap_add:
  - NET_ADMIN
  - SYS_ADMIN
```

**Причина 4: Неправильный Network ID**

```bash
# Проверьте логи
docker logs zerotier-sidecar | grep -i error

# Проверьте формат Network ID
# Должен быть 16 hex символов: 1234567890abcdef
```

### Проблема 2: Не могу достучаться до сервисов

**Симптомы**:
```bash
curl http://10.147.20.5:80
# Connection refused или timeout
```

**Шаг 1: Проверьте авторизацию устройства**

1. Перейдите на [my.zerotier.com](https://my.zerotier.com/)
2. Выберите вашу сеть
3. Найдите секцию "Members"
4. Найдите ваше устройство
5. Поставьте галочку **"Auth"**
6. Подождите 30 секунд

**Шаг 2: Проверьте проброс портов**

```bash
docker logs zerotier-sidecar | grep "Port forwarding"

# Должно показать:
# ✅ Port forwarding: 80 → nginx:80 (172.18.0.5)
```

Если пусто или есть ошибки:
```bash
# Проверьте .env файл
cat .env | grep PORT_FORWARD

# Проверьте формат
# Правильно: PORT_FORWARD=80:nginx:80,3000:app:3000
```

**Шаг 3: Проверьте локально**

```bash
# Из sidecar контейнера
docker exec zerotier-sidecar curl http://nginx:80

# Если работает → Проблема в ZeroTier
# Если не работает → Проблема в Docker сети
```

**Шаг 4: Проверьте Docker сеть**

```bash
docker network inspect my_app_network

# Убедитесь что оба контейнера в списке:
# - zerotier-sidecar
# - nginx (или ваш сервис)
```

Если контейнера нет в сети:
```yaml
# docker-compose.yml
services:
  zerotier-sidecar:
    networks:
      - app_network  # Добавьте

  nginx:
    networks:
      - app_network  # Добавьте

networks:
  app_network:
    name: my_app_network
```

**Шаг 5: Проверьте firewall**

```bash
# Проверьте iptables в контейнере
docker exec zerotier-sidecar iptables -L -n

# Проверьте firewall хоста (если Gateway режим)
sudo ufw status
sudo iptables -L -n
```

### Проблема 3: Имя контейнера не резолвится

**Симптомы**:
```bash
docker exec zerotier-sidecar nslookup nginx
# Server failed или NXDOMAIN
```

**Решение 1: Проверьте одинаковая ли сеть**

```bash
docker network inspect my_app_network

# Должны быть оба:
# - zerotier-sidecar
# - nginx
```

**Решение 2: Используйте IP адрес**

```bash
# Найдите IP контейнера
docker inspect nginx | grep IPAddress

# Пример вывода:
"IPAddress": "172.18.0.5"

# Используйте в .env
PORT_FORWARD=80:172.18.0.5:80
```

**Решение 3: Проверьте DNS в контейнере**

```bash
# Проверьте DNS настройки
docker exec zerotier-sidecar cat /etc/resolv.conf

# Должно показать:
nameserver 127.0.0.11  # Docker embedded DNS
```

**Решение 4: Перезапустите контейнеры**

```bash
docker-compose down
docker-compose up -d
```

### Проблема 4: Gateway режим не работает

**Симптомы**:
```bash
curl http://YOUR_PUBLIC_IP:80
# Connection refused
```

**Шаг 1: Проверьте версию образа**

```bash
docker inspect zerotier-sidecar | grep Image

# Должно показать: alexbic/zerotier-sidecar:gateway
# НЕ: alexbic/zerotier-sidecar:latest
```

Если неправильная версия:
```yaml
# docker-compose.yml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:gateway  # v2.x!
```

```bash
docker-compose pull
docker-compose up -d
```

**Шаг 2: Проверьте GATEWAY_MODE**

```bash
cat .env | grep GATEWAY_MODE

# Должно быть: GATEWAY_MODE=true
```

**Шаг 3: Проверьте публикацию портов**

```bash
docker ps | grep zerotier-sidecar

# Должно показать:
# 0.0.0.0:80->80/tcp
# 0.0.0.0:443->443/tcp
```

Если портов нет:
```yaml
# docker-compose.yml
services:
  zerotier-sidecar:
    ports:
      - "80:80"
      - "443:443"
```

```bash
docker-compose up -d
```

**Шаг 4: Проверьте firewall хоста**

```bash
# Проверка ufw
sudo ufw status

# Должны быть разрешены:
# 80/tcp ALLOW Anywhere
# 443/tcp ALLOW Anywhere

# Добавьте если нужно
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

**Шаг 5: Проверьте формат PORT_FORWARD**

Gateway режим требует ZeroTier IP:

```bash
# ❌ Неправильно для Gateway
PORT_FORWARD=80:nginx:80

# ✅ Правильно для Gateway
PORT_FORWARD=80:10.147.20.5:80
```

**Шаг 6: Проверьте доступность ZeroTier сервиса**

```bash
# Из sidecar контейнера
docker exec zerotier-sidecar ping 10.147.20.5
docker exec zerotier-sidecar curl http://10.147.20.5:80
```

### Проблема 5: ZeroTier не подключается

**Симптомы**:
```bash
docker exec zerotier-sidecar zerotier-cli status
# 200 info <node_id> OFFLINE
```

**Решение 1: Проверьте интернет подключение**

```bash
docker exec zerotier-sidecar ping 8.8.8.8
```

**Решение 2: Проверьте авторизацию**

1. Перейдите на [my.zerotier.com](https://my.zerotier.com/)
2. Проверьте что устройство авторизовано
3. Если нет - поставьте галочку "Auth"

**Решение 3: Переподключитесь**

```bash
# Выйдите из сети
docker exec zerotier-sidecar zerotier-cli leave <network_id>

# Подождите 5 секунд

# Присоединитесь снова
docker exec zerotier-sidecar zerotier-cli join <network_id>

# Проверьте статус
docker exec zerotier-sidecar zerotier-cli listnetworks
```

**Решение 4: Перезапустите контейнер**

```bash
docker-compose restart zerotier-sidecar

# Подождите 30 секунд
docker exec zerotier-sidecar zerotier-cli status
```

**Решение 5: Проверьте ZeroTier порт**

```bash
# ZeroTier использует UDP порт 9993
sudo ufw allow 9993/udp

# Проверьте firewall хоста
sudo iptables -L -n | grep 9993
```

### Проблема 6: Проблемы производительности

**Симптомы**:
- Медленная скорость
- Высокий CPU/память
- Timeout подключений

**Диагностика**:

```bash
# Статистика ресурсов
docker stats zerotier-sidecar

# Количество подключений
docker exec zerotier-sidecar netstat -an | grep ESTABLISHED | wc -l

# ZeroTier peers
docker exec zerotier-sidecar zerotier-cli listpeers
```

**Решение 1: Увеличьте ресурсы**

```yaml
# docker-compose.yml
services:
  zerotier-sidecar:
    deploy:
      resources:
        limits:
          cpus: '1.0'  # Увеличьте с 0.5
          memory: 512M  # Увеличьте с 256M
```

**Решение 2: Проверьте ZeroTier маршруты**

```bash
# Проверьте используется ли peer-to-peer или через relay
docker exec zerotier-sidecar zerotier-cli listpeers

# Ищите "RELAY" - это медленнее чем "DIRECT"
```

**Решение 3: Оптимизируйте правила проброса**

```bash
# Уберите неиспользуемые правила
# ❌ Плохо: 50 правил
PORT_FORWARD=1:app:1,2:app:2,...,50:app:50

# ✅ Хорошо: Только нужные
PORT_FORWARD=80:web:80,443:web:443,22:ssh:22
```

### Проблема 7: Hybrid режим конфликты портов

**Симптомы**:
```bash
docker logs zerotier-sidecar
# Error: Address already in use
```

**Решение: Разделяйте порты**

```bash
# Примечание: BACKEND_FORWARD/GATEWAY_FORWARD - планируемый функционал
# Текущая версия (v2.0.x): используйте PORT_FORWARD

# ❌ Плохо: Конфликт портов
PORT_FORWARD=80:web:80,80:10.147.20.5:80

# ✅ Хорошо: Разные порты
PORT_FORWARD=8080:web:80,80:10.147.20.5:80
```

## 🛠️ Продвинутая диагностика

### Полная диагностика

```bash
#!/bin/bash
echo "=== Container Status ==="
docker ps -a | grep zerotier-sidecar

echo "\n=== Container Logs ==="
docker logs --tail 50 zerotier-sidecar

echo "\n=== ZeroTier Status ==="
docker exec zerotier-sidecar zerotier-cli status

echo "\n=== ZeroTier Networks ==="
docker exec zerotier-sidecar zerotier-cli listnetworks

echo "\n=== Docker Network ==="
docker network inspect my_app_network | grep -A 10 Containers

echo "\n=== Port Forwarding ==="
docker logs zerotier-sidecar | grep "Port forwarding"

echo "\n=== Active Connections ==="
docker exec zerotier-sidecar netstat -tuln | grep LISTEN

echo "\n=== Resource Usage ==="
docker stats zerotier-sidecar --no-stream
```

Сохраните как `diagnose.sh`, выполните:
```bash
chmod +x diagnose.sh
./diagnose.sh > diagnostic-report.txt
```

### Сбор информации для issue

Если нужно открыть issue на GitHub, соберите:

```bash
# 1. Версия
docker inspect zerotier-sidecar | grep -A 3 Image

# 2. Конфигурация
cat docker-compose.yml
cat .env

# 3. Логи
docker logs zerotier-sidecar > logs.txt

# 4. ZeroTier информация
docker exec zerotier-sidecar zerotier-cli status
docker exec zerotier-sidecar zerotier-cli listnetworks

# 5. Docker сеть
docker network inspect <network_name>
```

## 📚 Дополнительные ресурсы

- **[Справочник конфигурации](Configuration.ru)** - Все параметры настройки
- **[FAQ](FAQ.ru)** - Часто задаваемые вопросы
- **[GitHub Issues](https://github.com/alexbic/zerotier-sidecar/issues)** - Сообщить о проблеме
- **[ZeroTier документация](https://docs.zerotier.com/)** - Официальная документация ZeroTier

---

**Всё ещё нужна помощь?** Откройте [GitHub Issue](https://github.com/alexbic/zerotier-sidecar/issues) с диагностической информацией.
