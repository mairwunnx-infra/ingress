# Ingress Portainer стек

[![AI Capable](https://img.shields.io/badge/AI-Capable-brightgreen?style=flat&logo=openai&logoColor=white)](https://github.com/mairwunnx-infra/ingress)
[![Docker](https://img.shields.io/badge/Docker-Available-2496ED?style=flat&logo=docker&logoColor=white)](https://github.com/mairwunnx-infra/ingress/pkgs/container/ingress)
[![Traefik](https://img.shields.io/badge/Traefik-v3.6-24A1C1?style=flat&logo=traefikproxy&logoColor=white)](https://traefik.io/)
[![Nginx](https://img.shields.io/badge/Nginx-latest-009639?style=flat&logo=nginx&logoColor=white)](https://nginx.org/)


Ingress стек для маршрутизации трафика в инфраструктуре сервера.

**Traefik** v3 используется специфично для роутинга TCP соединений с TLS - в первую очередь для **Redis** и **PostgreSQL**. Обеспечивает безопасное подключение к базам данных с шифрованием на транспортном уровне.

Основной обратный прокси - **Nginx Proxy Manager** (NPM), который отвечает за HTTPS проксирование всех веб-сервисов инфраструктуры. NPM предоставляет удобный веб-интерфейс для управления доменами, SSL-сертификатами и правилами проксирования.

В `docker-compose.yaml` настроены оба сервиса с интеграцией в общую сеть `infra`, что позволяет легко маршрутизировать трафик к другим сервисам инфраструктуры.

Конфигурации находятся в директории `configurations/`, где можно настроить правила роутинга Traefik и параметры Nginx.

> Примечание: убедитесь, что домены настроены корректно в NPM и DNS записи указывают на ваш сервер.

### Связные ссылки:

- [Infra Zygote](https://github.com/mairwunnx-infra/zygote) - Зигота/основа инфраструктуры, которую я использую для своего сервера.
- [Infra Xi Manager](https://github.com/mairwunnx-infra/ximanager) - Portainer стек для проекта Xi Manager.
- [Infra Dickobrazz](https://github.com/mairwunnx-infra/dickobrazz) - Portainer стек для проекта Dickobrazz.
- [Infra VS Code](https://github.com/mairwunnx-infra/vscode) - Portainer стек для VS Code.
- [Infra GitLab](https://github.com/mairwunnx-infra/gitlab) - Portainer стек для GitLab.
- [Infra Jenkins](https://github.com/mairwunnx-infra/jenkins) - Portainer стек для Jenkins.

---

<img src="./media.png" alt="Русская сила" width="500">

🇷🇺 **Сделано в России с любовью.** ❤️

> 🫡 Made by Pavel Erokhin (Павел Ерохин), aka mairwunnx.