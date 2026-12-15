# EVI-Inmobiliaria — Despliegue con Docker Compose

Aplicación web de gestión inmobiliaria que hicimos para DESI(**Spring Boot / Java 17** + **MySQL 8.0**) desplegada mediante **Docker Compose** utilizando la imagen pública `ghcr.io/aldese/inmobiliaria-tp:1.0.0` y la imagen oficial `mysql:8.0`.

> **Nota sobre IP y portabilidad:** La dirección `192.168.0.146` corresponde a la máquina virtual utilizada durante la prueba local. Al reproducir este despliegue en otra computadora o entorno, utilizá la IP del host correspondiente o `http://localhost:8080`.

---

## Requisitos previos

* **Docker Engine** y **Docker Compose** (`docker compose` v2).
* **Git** para clonar este repositorio.
* Acceso a internet para descargar la imagen desde **GHCR** (`ghcr.io/aldese/inmobiliaria-tp:1.0.0`) y la base de datos desde **Docker Hub** (`mysql:8.0`).

---

## Despliegue paso a paso

### 1. Clonar el repositorio

```bash
git clone https://github.com/Aldese/EVI-Inmobiliaria.git
cd EVI-Inmobiliaria
```

### 2. Crear y configurar el archivo `.env`

El archivo `.env` no está versionado en Git. Copiá `.env.example` y completá valores reales (asegurándote de que `DB_PASSWORD` y `MYSQL_ROOT_PASSWORD` sean distintos y no queden placeholders):

```bash
cp .env.example .env
```

Ejemplo de configuración en `.env`:

```env
APP_IMAGE_TAG=1.0.0
APP_PORT=8080

DB_NAME=inmobiliaria_tp
DB_USER=inmobiliaria_user
DB_PASSWORD=tu_clave_app_segura
MYSQL_ROOT_PASSWORD=tu_clave_root_segura

JPA_DDL_AUTO=update
SQL_INIT_MODE=never
```

Podés validar que Docker Compose interpola correctamente las variables antes de iniciar:

```bash
docker compose config
```

### 3. Descargar imágenes y levantar los servicios

```bash
docker compose pull
docker compose up -d
```

### 4. Verificar estado y acceso

```bash
docker compose ps
```

Esperá a que `inmobiliaria-db` alcance el estado `healthy` y `inmobiliaria-app` esté `Up`, y accedé desde el navegador:

* En otra máquina o entorno local: `http://localhost:8080` o `http://<IP-DEL-HOST>:8080`
* En la VM de prueba original: `http://192.168.0.146:8080`

---

## Decisiones de construcción, red y persistencia

* **Versiones e imágenes:** Se fija `ghcr.io/aldese/inmobiliaria-tp:1.0.0` (empaquetada mediante `Dockerfile` con el `.jar` de Spring Boot sobre Java 17) y `mysql:8.0` para mantener compatibilidad y reproducibilidad.
* **Orden de arranque y salud:** El servicio `app` (`inmobiliaria-app`) depende de `db` (`inmobiliaria-db`) con `condition: service_healthy`, evitando intentos de conexión JDBC antes de que MySQL responda a su `healthcheck`. Ambos servicios configuran `restart: unless-stopped`.
* **Red y puertos:** Ambos servicios se comunican por la red interna de Docker Compose usando el nombre de servicio `db` en el puerto `3306`. Solo se publica `${APP_PORT:-8080}:8080` hacia el host; el puerto `3306` de MySQL no se expone al exterior del host.
* **Persistencia de datos:** MySQL monta el volumen nombrado `mysql_data` en `/var/lib/mysql`. Recrear el stack con `docker compose down` y `docker compose up -d` conserva los datos; ejecutar `docker compose down -v` elimina el volumen y reinicia la base desde cero.
* **Seguridad básica:** `.env.example` contiene únicamente valores ficticios y `.gitignore` excluye `.env` y archivos sensibles.

---

## Comprobación propia

* **Arranque y red:** Se levantó el stack en la VM (`192.168.0.146`), se verificó `inmobiliaria-db` (`healthy`) e `inmobiliaria-app` (`Up`) y se comprobó la respuesta HTTP en el puerto `8080`.
* **Persistencia:** Se cargaron datos desde la aplicación, se recreó el stack con `docker compose down` y `docker compose up -d` (sin `-v`) y se verificó que los registros se mantuvieron intactos.

---

## Detener o limpiar el entorno

* **Detener conservando los datos persistentes:**

```bash
docker compose down
```

* **Detener y eliminar el volumen de datos (`mysql_data`):**

```bash
docker compose down -v
```
