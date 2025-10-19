# ❓ Часто задаваемые вопросы (FAQ)

**🌐 Язык**: [English](FAQ) | **Русский**

Ответы на частые вопросы о ZeroTier Sidecar.

## 📦 Общие вопросы

### Что такое ZeroTier Sidecar?

ZeroTier Sidecar — это Docker контейнер, который служит мостом между ZeroTier сетями и Docker контейнерами. Он обеспечивает безопасный удалённый доступ к контейнеризированным сервисам или публикует ZeroTier сервисы в интернет.

### Какую версию использовать?

- **v1.x (`:latest`)**: Только Backend режим - Доступ к Docker контейнерам из ZeroTier сети
- **v2.x (`:gateway`)**: Все режимы - Backend, Gateway и Hybrid

**Рекомендация**: Используйте `:gateway` для максимальной гибкости, даже если сейчас нужен только Backend режим.

### В чём разница между Backend и Gateway режимом?

| Функция | Backend режим | Gateway режим |
|---------|---------------|---------------|
| **Трафик** | ZeroTier → Docker | Интернет → ZeroTier |
| **Применение** | Удалённый доступ к контейнерам | Публичный доступ к ZeroTier сервисам |
| **Цель** | Имена/IP контейнеров | ZeroTier IP |
| **Публичный IP** | Не требуется | Требуется |

### Можно ли использовать оба режима одновременно?

Да! Используйте **Hybrid режим** с v2.x (тег `:gateway`). См. документацию [Hybrid режима](Hybrid-Mode.ru).

## 🔧 Настройка и конфигурация

### Нужен ли публичный IP?

- **Backend режим**: Нет, нужен только доступ к ZeroTier сети
- **Gateway режим**: Да, требуется сервер с публичным IP
- **Hybrid режим**: Да, для Gateway функциональности

### Как получить ZeroTier Network ID?

1. Перейдите на [my.zerotier.com](https://my.zerotier.com/)
2. Зарегистрируйтесь / Войдите
3. Нажмите "Create A Network"
4. Скопируйте 16-символьный Network ID (например, `1234567890abcdef`)

### Можно ли использовать несколько ZeroTier сетей?

Да! Разделяйте network ID запятыми:

```bash
ZT_NETWORK=network1_id,network2_id,network3_id
```

### Какие минимальные требования Docker?

- **Docker**: 20.10+
- **Docker Compose**: 1.29+ (рекомендуется v2)
- **Привилегии**: Требуется `privileged: true` и устройство `/dev/net/tun`
- **Capabilities**: `NET_ADMIN` и `SYS_ADMIN`

### Зачем нужен privileged режим?

ZeroTier создаёт виртуальный сетевой интерфейс (`zt0`), для которого требуется:
- Доступ к устройству `/dev/net/tun`
- Capability `NET_ADMIN` для настройки сети
- `SYS_ADMIN` для изменения таблицы маршрутизации

Это стандарт для любого VPN/tunnel ПО в контейнерах.

## 🌐 Сеть

### Можно ли использовать имена контейнеров в PORT_FORWARD?

**Backend режим**: Да! Имена контейнеров резолвятся автоматически:
```bash
PORT_FORWARD=80:nginx:80,3000:app:3000
```

**Gateway режим**: Нет, используйте только ZeroTier IP:
```bash
# Примечание: GATEWAY_FORWARD - планируемый функционал для будущих версий
# Текущая версия (v2.0.x): используйте PORT_FORWARD для всех режимов
PORT_FORWARD=80:10.147.20.5:80
```

### Как работает резолвинг имён контейнеров?

Sidecar использует встроенный DNS Docker (127.0.0.11) для резолвинга имён контейнеров в IP при запуске. Контейнеры должны быть в одной Docker сети.

### Что если резолвинг имён контейнеров не работает?

Используйте IP адреса:

```bash
# Найдите IP контейнера
docker inspect my-container | grep IPAddress

# Используйте IP в PORT_FORWARD
PORT_FORWARD=80:172.18.0.5:80
```

### Могут ли контейнеры быть в разных Docker сетях?

Sidecar может подключаться к нескольким сетям:

```yaml
services:
  zerotier-sidecar:
    networks:
      - network1
      - network2
      - network3
```

Затем используйте имена контейнеров из любой сети в `PORT_FORWARD`.

### Какие порты можно пробрасывать?

Любые TCP/UDP порты от 1-65535. Частые примеры:
- **HTTP**: 80, 8080
- **HTTPS**: 443, 8443
- **SSH**: 22
- **База данных**: 3306 (MySQL), 5432 (PostgreSQL)
- **Кастомные**: Любой порт приложения

### Можно ли пробросить один порт на несколько контейнеров?

Нет, каждый внешний порт может пробрасываться только на одну цель. Используйте разные внешние порты:

```bash
# ❌ Неправильно: Порт 80 используется дважды
PORT_FORWARD=80:web1:80,80:web2:80

# ✅ Правильно: Разные внешние порты
PORT_FORWARD=8001:web1:80,8002:web2:80
```

## 🔐 Безопасность

### Безопасен ли ZeroTier?

Да! ZeroTier обеспечивает:
- **End-to-end шифрование**: 256-битное шифрование
- **Аутентификация**: Требуется авторизация устройства
- **Приватные сети**: Сети приватны по умолчанию
- **Flow rules**: Детальный контроль доступа

### Как ограничить доступ для определённых IP?

Используйте `ALLOWED_SOURCES` (Gateway режим):

```bash
# Разрешить определённые IP/диапазоны
ALLOWED_SOURCES=203.0.113.0/24,198.51.100.50/32
```

Backend режим автоматически ограничен ZeroTier сетью.

### Стоит ли публиковать порты баз данных?

**Для разработки**: OK с осторожностью
```bash
PORT_FORWARD=5432:postgres:5432
```

**Для production**: Используйте SSH туннель
```bash
# Публикуйте только SSH
PORT_FORWARD=22:ssh:22

# Затем туннель
ssh -L 5432:postgres:5432 user@ZEROTIER_IP
```

### Можно ли использовать SSL/TLS?

Да, несколько вариантов:

**1. Целевой сервис обрабатывает SSL**:
```bash
PORT_FORWARD=443:web:443
```

**2. SSL termination proxy**:
```bash
# Nginx с SSL → backend HTTP
PORT_FORWARD=443:nginx-ssl:443
```

**3. Let's Encrypt** на целевом сервисе

## 🚀 Производительность

### Какие накладные расходы на производительность?

Минимальные:
- **ZeroTier**: ~1-5мс задержка (зависит от расстояния между peer)
- **Проброс портов**: Незначительные (<1мс)
- **CPU**: Низкое (<5% для типичного трафика)
- **Память**: ~50-100MB

### Можно ли использовать в production?

Да! ZeroTier Sidecar готов для production:
- **Пропускная способность**: Зависит от ZeroTier сети и ресурсов хоста
- **Подключения**: Обрабатывает тысячи одновременных подключений
- **Надёжность**: Автоматическое переподключение и failover

### Сколько портов можно пробрасывать?

Нет жёсткого лимита, но рекомендации:
- **Типично**: 1-10 портов
- **Максимум протестированный**: 50+ портов
- **Лучшая практика**: Пробрасывайте только необходимое

### Замедлит ли это мои контейнеры?

Нет. Sidecar действует как сетевой прокси и не влияет на производительность контейнеров. Поток трафика: `Клиент → Sidecar → Контейнер`, с незначительными накладными расходами.

## 🔄 Эксплуатация

### Как обновить контейнер?

```bash
# Загрузите последний образ
docker-compose pull

# Пересоздайте контейнер
docker-compose up -d
```

Ваша ZeroTier identity сохраняется в volume.

### Изменится ли ZeroTier IP после перезапуска?

Нет, если вы сохраняете volume с данными:

```yaml
volumes:
  - ./sidecar-data:/var/lib/zerotier-one  # Постоянная identity
```

Без сохранения вы получите новый IP и потребуется повторная авторизация.

### Как сделать бэкап конфигурации?

```bash
# Бэкап ZeroTier identity
tar -czf zerotier-backup.tar.gz sidecar-data/

# Бэкап конфигурации
cp .env .env.backup
cp docker-compose.yml docker-compose.yml.backup
```

### Можно ли запустить несколько sidecar?

Да! Используйте разные имена контейнеров и сети:

```yaml
services:
  zerotier-sidecar-1:
    container_name: zt-sidecar-1
    environment:
      - ZT_NETWORK=network1_id

  zerotier-sidecar-2:
    container_name: zt-sidecar-2
    environment:
      - ZT_NETWORK=network2_id
```

### Как проверить что всё работает?

```bash
# 1. Проверьте статус контейнера
docker ps | grep zerotier-sidecar

# 2. Проверьте ZeroTier подключение
docker exec zerotier-sidecar zerotier-cli status

# 3. Проверьте членство в сети
docker exec zerotier-sidecar zerotier-cli listnetworks

# 4. Проверьте логи
docker logs zerotier-sidecar

# 5. Проверьте связность
ping ZEROTIER_IP
```

## 🐛 Устранение проблем

### Контейнер постоянно перезагружается

Частые причины:

**1. Отсутствует ZT_NETWORK**:
```bash
# Добавьте в .env
ZT_NETWORK=your_network_id
```

**2. Нет доступа к /dev/net/tun**:
```yaml
devices:
  - /dev/net/tun:/dev/net/tun  # Обязательно!
```

**3. Не privileged**:
```yaml
privileged: true  # Обязательно!
```

### Не могу достучаться до сервисов

**1. Проверьте авторизацию контейнера** в ZeroTier Central

**2. Проверьте проброс портов**:
```bash
docker logs zerotier-sidecar | grep "Port forwarding"
```

**3. Проверьте локально**:
```bash
docker exec zerotier-sidecar curl http://target-service:80
```

**4. Проверьте firewall**:
```bash
# Firewall хоста
sudo ufw status

# Firewall контейнера
docker exec zerotier-sidecar iptables -L -n
```

### Имя контейнера не резолвится

**1. Убедитесь в одинаковой сети**:
```yaml
services:
  zerotier-sidecar:
    networks:
      - app_network

  target-service:
    networks:
      - app_network  # Должна быть та же!
```

**2. Проверьте DNS**:
```bash
docker exec zerotier-sidecar nslookup target-service
```

**3. Используйте IP как запасной вариант**:
```bash
docker inspect target-service | grep IPAddress
```

### Gateway режим не работает

**1. Проверьте v2.x образ**:
```yaml
image: alexbic/zerotier-sidecar:gateway  # Не :latest
```

**2. Включите gateway режим**:
```bash
GATEWAY_MODE=true
```

**3. Опубликуйте порты**:
```yaml
ports:
  - "80:80"
  - "443:443"
```

## 🆚 Сравнения

### ZeroTier Sidecar vs VPN?

| Функция | ZeroTier Sidecar | Традиционный VPN |
|---------|------------------|------------------|
| **Настройка** | Простая (Docker Compose) | Сложная (настройка VPN сервера) |
| **Накладные расходы** | Низкие | Средние-Высокие |
| **Peer-to-peer** | Да (прямые подключения) | Нет (через VPN сервер) |
| **Выборочный доступ** | Да (по контейнерам) | Нет (всё или ничего) |
| **Проброс портов** | Встроенный | Ручная настройка |
| **Лучше для** | Доступ к контейнерам | Полный доступ к сети |

### v1.x vs v2.x?

| Функция | v1.x (`:latest`) | v2.x (`:gateway`) |
|---------|------------------|-------------------|
| **Backend режим** | ✅ Да | ✅ Да |
| **Gateway режим** | ❌ Нет | ✅ Да |
| **Hybrid режим** | ❌ Нет | ✅ Да |
| **Размер образа** | Меньше | Немного больше |
| **Рекомендуется** | Legacy/простые случаи | Новые проекты |

## 📚 Ресурсы

### Где узнать больше?

- **[Быстрый старт](Quick-Start-Guide.ru)** - 5-минутная настройка
- **[Справочник конфигурации](Configuration.ru)** - Все опции
- **[Backend режим](Backend-Mode.ru)** - Примеры использования
- **[Gateway режим](Gateway-Mode.ru)** - Публичная публикация
- **[Hybrid режим](Hybrid-Mode.ru)** - Комбинированные режимы
- **[Troubleshooting](Troubleshooting.ru)** - Решение проблем

### Где получить помощь?

- **GitHub Issues**: [Сообщить о баге](https://github.com/alexbic/zerotier-sidecar/issues)
- **GitHub Discussions**: [Задать вопрос](https://github.com/alexbic/zerotier-sidecar/discussions)
- **ZeroTier документация**: [Документация ZeroTier](https://docs.zerotier.com/)

### Как внести вклад?

1. Сделайте fork репозитория
2. Создайте feature ветку
3. Внесите изменения
4. Отправьте pull request

См. [GitHub репозиторий](https://github.com/alexbic/zerotier-sidecar) для деталей.

## 💡 Продвинутые темы

### Можно ли использовать с Docker Swarm / Kubernetes?

**Docker Swarm**: Да, с особенностями:
```yaml
services:
  zerotier-sidecar:
    deploy:
      mode: global  # Один на узел
    volumes:
      - zerotier-data:/var/lib/zerotier-one
```

**Kubernetes**: Возможно, но официально не поддерживается. Рассмотрите использование ZeroTier DaemonSet.

### Можно ли автоматизировать авторизацию устройств?

Не напрямую (функция безопасности), но можно:

1. **Использовать API**: ZeroTier Central API для автоматизации
2. **Flow rules**: Авто-разрешение на основе identity
3. **Скрипты**: Мониторинг и авторизация через API

### Можно ли мониторить трафик?

Да:

```bash
# Трафик в реальном времени
docker exec zerotier-sidecar iftop -i zt0

# Статистика подключений
docker exec zerotier-sidecar netstat -an | grep ESTABLISHED

# Docker статистика
docker stats zerotier-sidecar
```

### Поддерживается ли IPv6?

ZeroTier поддерживает IPv6. При проблемах:

```yaml
sysctls:
  - net.ipv6.conf.all.disable_ipv6=1  # Отключить при необходимости
```

---

**Остались вопросы?** См. [Troubleshooting](Troubleshooting.ru) или спросите в [GitHub Discussions](https://github.com/alexbic/zerotier-sidecar/discussions).
