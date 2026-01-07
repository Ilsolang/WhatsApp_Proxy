# Official WhatsApp Proxy (iOS Optimized)

Репозиторий содержит конфигурацию для развертывания официального прокси-сервера WhatsApp (`whatsapp/proxy`). Настройка оптимизирована для корректной работы **Медиа (фото, видео, голос)** на устройствах **iOS (iPhone)**.

## 🛠 Подготовка системы

### 1. Требования
- Docker и Docker Compose.
- Открытые порты на уровне хостинг-провайдера.

### 2. Установка Docker и Compose

#### Ubuntu / Debian:

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
```

#### CentOS / RHEL:
```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install -y docker-ce docker-ce-cli containerd.io docker-compose-v2
sudo systemctl enable --now docker
```

## 🚀 Установка и запуск

1. Клонируйте репозиторий:
```bash
git clone https://github.com/Ilsolang/WhatsApp_Proxy.git
cd WhatsApp_Proxy
```

2. Подключите официальный репозиторий WhatsApp как подмодуль или просто склонируйте его в папку:
```bash
git clone https://github.com/WhatsApp/proxy.git .
```

3. Настройте конфигурацию:

    - Откройте файл ```docker-compose.yml```
    - В переменной ```PROXY_IP``` укажите внешний IP вашего сервера.

4. Запустите сервис:
```bash
docker compose up -d
```

## 🛡 Настройка Firewall

Для работы всех функций WhatsApp необходимо открыть следующие порты:

#### UFW (Ubuntu / Debian):
```bash
sudo ufw allow 80,443,5222,587,8080,8443/tcp
sudo ufw reload
```

#### Firewalld (CentOS / RHEL):
```bash
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --permanent --add-port=5222/tcp
sudo firewall-cmd --permanent --add-port=587/tcp
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --permanent --add-port=8443/tcp
sudo firewall-cmd --reload
```

## 🔗 Подключение на iOS (iPhone)

Перейдите в **Настройки -> Данные и хранилище -> Прокси-сервер -> Настроить прокси-сервер**

1. **IP-адрес (Хост):** Ваш внешний IP.
2. **Порт чата:** ```443```
3. **TLS для чата:** Включено (Зеленый переключатель).
4. **Порт медиа:** ```587```

## 📝 Особенности

- **PROXY_IP:** Без указания реального внешнего IP в конфиге медиа-файлы передаваться не будут.
- **Сборка:** Процесс сборки из исходников (флаг ```--build```) обязателен для применения конфигурации HAProxy внутри контейнера.




