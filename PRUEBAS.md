# Informe de pruebas

Todas las órdenes que se lanzan en el equipo se ejecutan desde el directorio `ansible/` del clon, después de `terraform apply` y `ansible-playbook site.yaml`. Las IP de la red NAT cambian en cada despliegue, así que se sacan con `terraform output` en la propia orden.

## Modificación 1: SAN iSCSI para los datos de MariaDB

Qué demuestra: que `bd` tiene montado en `/var/lib/mariadb` el disco que exporta `san` por iSCSI, y que los datos de la aplicación se guardan en ese disco de la SAN y no en el disco de `bd`.

### 1.1. El disco iSCSI de san está conectado y montado en bd

- Dónde: equipo
- Orden:
  ```bash
  ansible bd -m stat -a "path=/dev/disk/by-path/ip-10.0.0.30:3260-iscsi-iqn.2026-11.org.ismael:bd-lun-1"
  ansible bd -m setup -a "filter=ansible_mounts"
  ```
- Resultado esperado: el `stat` sale con `"exists": true`, `"islnk": true` y `"lnk_source": "/dev/sda"` (el disco iSCSI). En `ansible_mounts` aparece un montaje con `"device": "/dev/sda"`, `"fstype": "ext4"` y `"mount": "/var/lib/mariadb"`.

### 1.2. Los mensajes de la aplicación se guardan en la SAN

- Dónde: navegador y equipo
- Orden: en el navegador, entrar en `https://www.ismael.org`, pulsar "Nuevo mensaje" y publicar un mensaje con nombre `Prueba` y texto `Mensaje en la SAN`. Después, en el equipo:
  ```bash
  ansible bd -b -m community.mysql.mysql_query -a "login_unix_socket=/run/mysqld/mysqld.sock login_db=guestbook query='SELECT name, message FROM messages'"
  ansible bd -b -m find -a "paths=/var/lib/mariadb/guestbook"
  ```
- Resultado esperado: la consulta devuelve `"name": "Prueba"` y `"message": "Mensaje en la SAN"`. El `find` lista el fichero `"path": "/var/lib/mariadb/guestbook/messages.ibd"`, que es la tabla de mensajes y está dentro de `/var/lib/mariadb`, el montaje del disco iSCSI de la prueba 1.1.

## Modificación 2: proxy inverso con HTTPS y CA propia

Qué demuestra: que la aplicación se sirve por HTTPS con un certificado firmado por la CA propia (el HTTP redirige a HTTPS), y que `web` ya no es accesible desde fuera: solo se llega a ella a través del proxy.

### 2.1. Redirección a HTTPS y certificado firmado por la CA propia

- Dónde: equipo
- Orden:
  ```bash
  ansible localhost -m uri -a "url=http://www.ismael.org follow_redirects=none status_code=301"
  ansible localhost -m uri -a "url=https://www.ismael.org ca_path=ca/ca.crt"
  ```
- Resultado esperado: la primera sale `SUCCESS` con `"status": 301` y `"location": "https://www.ismael.org/"`. La segunda sale `SUCCESS` con `"status": 200`, validando el certificado solo con `ca/ca.crt` (la CA propia).

### 2.2. web solo es accesible a través del proxy

- Dónde: equipo
- Orden:
  ```bash
  ansible localhost -m uri -a "url=http://$(terraform -chdir=../opentofu output -json web | jq -r .ip_nat) timeout=5"
  ansible proxy -m uri -a "url=http://10.0.0.10"
  ```
- Resultado esperado: la primera (directo a la IP NAT de `web`) sale `FAILED!` con `Errno 111` `Conexión rehusada`. La segunda (desde el proxy por la red de datos) sale `SUCCESS` con `"status": 200`.

## Modificación 3: bastión SSH con hardening y fail2ban

Qué demuestra: que Ansible entra en las máquinas internas saltando por el proxy, y que `web`, `bd` y `san` ya no aceptan SSH desde la red NAT: el proxy es la única puerta de entrada.

### 3.1. Ansible entra en las máquinas internas a través del proxy

- Dónde: equipo
- Orden:
  ```bash
  ansible all -m ping
  ansible web -m setup -a "filter=ansible_env"
  ```
- Resultado esperado: `"ping": "pong"` en `web`, `bd`, `san` y `proxy`. En `ansible_env` de `web`, `"SSH_CLIENT"` empieza por `10.0.0.5` y `"SSH_CONNECTION"` es `10.0.0.5 <puerto> 10.0.0.10 22`: la conexión a `web` viene del proxy.

### 3.2. El SSH de web está cerrado desde la red NAT y el del proxy abierto

- Dónde: equipo
- Orden:
  ```bash
  ansible localhost -m wait_for -a "host=$(terraform -chdir=../opentofu output -json web | jq -r .ip_nat) port=22 timeout=5"
  ansible localhost -m wait_for -a "host=$(terraform -chdir=../opentofu output -json proxy | jq -r .ip_nat) port=22 timeout=5"
  ```
- Resultado esperado: la primera (IP NAT de `web`) sale `FAILED!` con `Timeout when waiting for 192.168.200.x:22`. La segunda (IP NAT del proxy) sale `SUCCESS` con `"state": "started"` y `"port": 22`.
