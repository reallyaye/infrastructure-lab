# Проверка Infrastructure Lab с помощью Ansible

Сценарий проверяет Python, Git, Docker, Docker Compose, конфигурацию
проекта и доступность API и базы данных.

Для запуска нужны Linux или WSL, Ansible, Python, Git и работающий Docker.
Сервисы Infrastructure Lab должны быть запущены.

Запуск из корня проекта:

```bash
ansible-playbook -i ansible/inventory.ini ansible/check-environment.yml
```

Сценарий не запускает контейнеры. Если всё в порядке, в конце будет `failed=0`.
