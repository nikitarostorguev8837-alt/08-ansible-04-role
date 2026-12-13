# Ansible playbook: ClickHouse, Vector и LightHouse

Playbook устанавливает и настраивает три продукта на отдельных хостах Ubuntu 22.04:

- ClickHouse — через внешнюю роль `clickhouse` версии `1.13`;
- Vector — через роль `vector` из репозитория `vector-role`;
- LightHouse и Nginx — через роль `lighthouse` из репозитория `lighthouse-role`.

## Репозитории решения

- [Vector role](https://github.com/nikitarostorguev8837-alt/vector-role)
- [LightHouse role](https://github.com/nikitarostorguev8837-alt/lighthouse-role)
- [Playbook](https://github.com/nikitarostorguev8837-alt/08-ansible-04-role)

Для ClickHouse создаётся база данных `logs`. Vector генерирует демонстрационные сообщения и направляет их в журнал службы. LightHouse публикуется Nginx на порту 80.
