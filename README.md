# Práctica Ansible - Laboratorio con Docker

## Objetivo
Crear un laboratorio con dos servidores Linux usando Docker y administrarlos con Ansible, ejecutando tareas de configuración básica: obtención de información del sistema, creación de directorios y archivos, uso de loops y condicionales.

## Requisitos
- Docker
- Ansible

## Comandos para iniciar los contenedores

```bash
docker compose up -d
docker ps
```

## Comando para ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Captura de la ejecución exitosa

![Ejecución exitosa](captura-ejecucion.png)
