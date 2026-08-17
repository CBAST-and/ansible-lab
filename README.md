# Ansible Lab - Dos servidores Linux con Docker

## Objetivo de la practica

Crear un laboratorio con dos servidores Linux (Ubuntu 24.04) utilizando
Docker, y administrarlos con Ansible usando la conexion nativa `docker`
(sin necesidad de SSH) para automatizar tareas basicas de configuracion:
obtencion de informacion del sistema, creacion de directorios y archivos,
uso de loops y condicionales.

## Requisitos

- Docker instalado
- Ansible instalado

## Comandos para iniciar los contenedores

```bash
docker compose up -d
docker ps
```

Instalar Python en cada contenedor (requerido por Ansible):

```bash
docker exec -it server1 bash -c "apt update && apt install -y python3"
docker exec -it server2 bash -c "apt update && apt install -y python3"
```

## Comprobar la conexion

```bash
ansible docker -i inventory.ini -m ping
```

## Comando para ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```