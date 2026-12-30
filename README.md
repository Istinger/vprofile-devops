# VProfile: del aprovisionamiento manual a la automatización

Despliegue de una aplicación web Java multicapa en 5 máquinas virtuales con Vagrant y VirtualBox.

**Parte 1 (este avance):** instalación y configuración manual de cada servicio.
**Parte 2 (en curso):** aprovisionamiento automatizado con scripts de shell, en `vagrant/Automated_provisioning_WinMacIntel`.

## Arquitectura

```mermaid
flowchart LR
    U[Navegador] -->|80| W[web01<br/>Nginx]
    W -->|8080| A[app01<br/>Tomcat]
    A -->|3306| D[db01<br/>MariaDB]
    A -->|11211| M[mc01<br/>Memcached]
    A -->|5672| R[rmq01<br/>RabbitMQ]
```

| VM | Función | IP | Sistema | RAM |
|---|---|---|---|---|
| web01 | Proxy inverso (Nginx) | 192.168.56.11 | Ubuntu 22.04 | 800 MB |
| app01 | Servidor de aplicaciones (Tomcat) | 192.168.56.12 | CentOS Stream 9 | 800 MB |
| rmq01 | Mensajería (RabbitMQ) | 192.168.56.13 | CentOS Stream 9 | 600 MB |
| mc01 | Caché (Memcached) | 192.168.56.14 | CentOS Stream 9 | 600 MB |
| db01 | Base de datos (MariaDB) | 192.168.56.15 | CentOS Stream 9 | 600 MB |

## Requisitos

- VirtualBox
- Vagrant con el plugin `vagrant-hostmanager`
- La aplicación se compila con Java 17 y Maven 3.9

## Cómo levantar el entorno

```bash
vagrant plugin install vagrant-hostmanager
cd vagrant/Manual_provisioning_WinMacIntel
vagrant up
```

Después se configura cada VM a mano (`vagrant ssh <nombre>`), en este orden:

1. **db01:** instalar MariaDB, crear la base `accounts` y su usuario, e importar `src/main/resources/db_backup.sql`.
2. **mc01:** instalar Memcached y hacer que escuche en `0.0.0.0`.
3. **rmq01:** instalar RabbitMQ y crear el usuario de la aplicación.
4. **app01:** instalar Java, Tomcat y Maven, compilar con `mvn install` y desplegar el `.war`.
5. **web01:** instalar Nginx y configurarlo como proxy inverso hacia `app01:8080`.

Las credenciales que usa la aplicación están en `src/main/resources/application.properties`. Son valores de laboratorio y no deben usarse en producción.

La aplicación queda disponible en `http://192.168.56.11`.

## Problemas que resolví

| Síntoma | Causa | Solución |
|---|---|---|
| Memcached no arrancaba: `bind(): Cannot assign requested address` | La opción `-l` incluía una dirección que la VM no podía usar (`::1`) | Dejar `OPTIONS="-l 0.0.0.0"` en `/etc/sysconfig/memcached` |
| `502 Bad Gateway` en Nginx, con Tomcat respondiendo en local | El firewall de `app01` bloqueaba el puerto 8080 (`No route to host`) | Abrir el puerto con `firewall-cmd` |
| La aplicación no conectaba con la base de datos, RabbitMQ ni Memcached | El firewall bloqueaba los puertos 3306, 5672 y 11211 | Abrir cada puerto en su VM |

Para abrir un puerto de forma permanente:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

## Parte 2: automatización

```bash
cd vagrant/Automated_provisioning_WinMacIntel
vagrant up
```

En este entorno `rmq01` usa la IP 192.168.56.16. Los dos entornos comparten el resto de IPs, así que no deben estar encendidos a la vez.

Correcciones sobre los scripts base del curso:

| Script | Error | Corrección |
|---|---|---|
| `memcache.sh` | Memcached quedaba en `failed` porque conservaba `::1` | Reemplazar toda la línea `OPTIONS` y quitar el arranque manual duplicado |
| `rabbitmq.sh` | `No route to host` en el puerto 5672 | Activar `firewalld` antes de abrir el puerto |
| `tomcat.sh` | Desactivaba el firewall | Mantenerlo activo y abrir solo el 8080 |
| `nginx.sh` | No configuraba firewall | Activar `ufw` con los puertos 22 y 80 |
| `Vagrantfile` | Falló la descarga de `centos/stream9` (502) | Usar `generic/centos9s` |

## Créditos

La aplicación VProfile, los `Vagrantfile` y los scripts base provienen de [hkhcoder/vprofile-project](https://github.com/hkhcoder/vprofile-project). Mi trabajo en este repositorio es el despliegue de la infraestructura, el diagnóstico de problemas y la documentación.
