# 🏠 ZeroTier Sidecar

**🌐 Язык**: [English](Home) | **Русский**

Мост между ZeroTier сетями и Docker контейнерами. Безопасный доступ к контейнерам из любой точки мира или публикация ZeroTier сервисов в интернет.

## 🎯 Что это такое?

ZeroTier Sidecar — это Docker контейнер, который соединяет вашу ZeroTier сеть с Docker контейнерами. Он работает как умный сетевой мост с тремя режимами:

### 📋 Режимы работы

- **🔙 Backend режим**: Доступ к Docker контейнерам из ZeroTier сети
  - Удалённый доступ к домашней лаборатории
  - Безопасный SSH туннель
  - Доступ к базам данных и API

- **🌉 Gateway режим**: Публикация ZeroTier сервисов в интернет
  - Публичный API gateway
  - Временный доступ для демонстраций
  - Балансировка нагрузки

- **🔄 Hybrid режим**: Оба режима одновременно
  - Приватные dev инструменты + публичный staging
  - Внутренние сервисы + публичный сайт
  - Максимальная гибкость

## ✨ Ключевые возможности

### 🎯 Три режима работы
- **Backend**: ZeroTier → Docker контейнеры
- **Gateway**: Интернет → ZeroTier сервисы
- **Hybrid**: Оба направления одновременно

### 🧠 Умные функции
- **Резолвинг имён контейнеров**: Используйте имена вместо IP
- **Автоматическая настройка**: Минимальная конфигурация
- **Гибкая маршрутизация**: Множественные правила проброса портов

### 🔐 Безопасность
- **Шифрование**: End-to-end шифрование ZeroTier
- **Изоляция сети**: Docker network изоляция
- **Контроль доступа**: IP фильтрация и ZeroTier flow rules

## 📚 Документация

### 🚀 Начало работы
- **[Быстрый старт](Quick-Start-Guide.ru)** - Настройка за 5 минут
- **[Справочник конфигурации](Configuration.ru)** - Все параметры настройки

### 📖 Режимы работы
- **[Режимы работы](Modes.ru)** - Backend, Gateway и Hybrid режимы

### 🔧 Помощь и устранение проблем
- **[Troubleshooting](Troubleshooting.ru)** - Решение частых проблем
- **[FAQ](FAQ.ru)** - Часто задаваемые вопросы

## 🐳 Docker образы

Docker образы доступны на **Docker Hub** и **GitHub Container Registry**:

**Docker Hub**: [`alexbic/zerotier-sidecar`](https://hub.docker.com/r/alexbic/zerotier-sidecar)
```bash
# Текущая версия v2.x - Все режимы (рекомендуется)
docker pull alexbic/zerotier-sidecar:latest

# Старая версия v1.x - Только Backend режим
docker pull alexbic/zerotier-sidecar:core
docker pull alexbic/zerotier-sidecar:v1.1.1
```

**GitHub Container Registry**: [`ghcr.io/alexbic/zerotier-sidecar`](https://github.com/alexbic/zerotier-sidecar/pkgs/container/zerotier-sidecar)
```bash
# Текущая версия v2.x - Все режимы (рекомендуется)
docker pull ghcr.io/alexbic/zerotier-sidecar:latest

# Старая версия v1.x - Только Backend режим
docker pull ghcr.io/alexbic/zerotier-sidecar:core
docker pull ghcr.io/alexbic/zerotier-sidecar:v1.1.1
```

**Примечание**: Ветки `main` и `gateway` были объединены. Теперь `:latest` предоставляет все возможности (v2.x) с обратной совместимостью. Старая версия v1.x Core доступна через теги `:core` и `:v1.1.1`.

## ⚡ Быстрая установка

### Backend режим (удалённый доступ к контейнерам)

```yaml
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
    environment:
      - ZT_NETWORK=your_network_id
      - PORT_FORWARD=80:nginx:80,3000:app:3000
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN
```

### Gateway режим (публикация в интернет)

```yaml
services:
  zerotier-sidecar:
    image: alexbic/zerotier-sidecar:latest  # v2.x включает Gateway режим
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
    environment:
      - ZT_NETWORK=your_network_id
      - GATEWAY_MODE=true
      - PORT_FORWARD=80:10.147.20.5:80
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN
```

## 🎓 Путь обучения

### 1. Новички
1. Прочитайте [Быстрый старт](Quick-Start-Guide.ru)
2. Выберите режим: [Backend, Gateway или Hybrid](Modes.ru)
3. Следуйте пошаговым инструкциям
4. Проверьте [Troubleshooting](Troubleshooting.ru) при проблемах

### 2. Опытные пользователи
1. Изучите [Справочник конфигурации](Configuration.ru)
2. Попробуйте [Hybrid режим](Modes.ru#-hybrid-режим)
3. Настройте безопасность и мониторинг
4. Оптимизируйте под свои нужды

### 3. Продвинутые сценарии
1. Множественные ZeroTier сети
2. Сложная маршрутизация
3. Интеграция с CI/CD
4. Кластерные развёртывания

## 🔗 Полезные ссылки

- **GitHub репозиторий**: [alexbic/zerotier-sidecar](https://github.com/alexbic/zerotier-sidecar)
- **Docker Hub**: [alexbic/zerotier-sidecar](https://hub.docker.com/r/alexbic/zerotier-sidecar)
- **GitHub Registry**: [ghcr.io](https://github.com/alexbic/zerotier-sidecar/pkgs/container/zerotier-sidecar)
- **ZeroTier Central**: [my.zerotier.com](https://my.zerotier.com/)
- **ZeroTier документация**: [docs.zerotier.com](https://docs.zerotier.com/)

## 💡 Примеры использования

### Домашняя лаборатория
```bash
# Доступ к домашним сервисам из любой точки
ZT_NETWORK=your_network_id
PORT_FORWARD=22:ssh:22,873:rsync:873,8080:portainer:9000
```

### Staging окружение
```bash
# Публичный доступ к staging серверу
GATEWAY_MODE=true
PORT_FORWARD=80:10.147.20.10:80,443:10.147.20.10:443
```

### Dev + Production
```bash
# Приватные dev инструменты + публичный сайт
# Примечание: BACKEND_FORWARD/GATEWAY_FORWARD - планируемый функционал
# Текущая версия (v2.0.x): используйте PORT_FORWARD для всех правил
GATEWAY_MODE=true
PORT_FORWARD=3000:frontend-dev:3000,8000:api-dev:8000,80:10.147.20.50:80,443:10.147.20.50:443
```

## 🆚 Сравнение версий

| Функция | v1.x (`:core`, `:v1.1.1`) | v2.x (`:latest`) |
|---------|---------------------------|------------------|
| Backend режим | ✅ | ✅ |
| Gateway режим | ❌ | ✅ |
| Hybrid режим | ❌ | ✅ |
| Статус | Legacy (поддержка) | Текущая версия |
| Рекомендуется | Для обратной совместимости | Для всех новых проектов |

## 🤝 Поддержка

- **Вопросы**: [GitHub Discussions](https://github.com/alexbic/zerotier-sidecar/discussions)
- **Баги**: [GitHub Issues](https://github.com/alexbic/zerotier-sidecar/issues)
- **Документация**: [Wiki](https://github.com/alexbic/zerotier-sidecar/wiki)

## 📄 Лицензия

MIT License - см. [LICENSE](https://github.com/alexbic/zerotier-sidecar/blob/main/LICENSE)

---

**Готовы начать?** Переходите к [Быстрому старту](Quick-Start-Guide.ru) →
