# Proyecto 1: Docker con dos contenedores comunicados

![CI](https://github.com/BryanEspinosaPo/docker-contenedores/actions/workflows/docker-build.yml/badge.svg)

API en **Flask (Python)** que guarda y lee datos en una base de datos **PostgreSQL**.
Ambos servicios corren en contenedores distintos, orquestados con Docker Compose.

## Arquitectura

```
Cliente (curl / navegador)
        |  http://localhost:5000  (o el puerto definido en API_PORT)
        v
+------------------+     red_proyecto      +-------------------+
|  api (Flask)     | --------------------> |  db (PostgreSQL)  |
|  puerto 5000     |   host = "db"         |  puerto 5432      |
+------------------+  (nombre del servicio)+---------+---------+
                                                     |
                                              volumen datos_postgres
```

La API se conecta a la base de datos usando el **nombre del servicio** (`db`),
no `localhost` ni una IP fija. Docker Compose crea un DNS interno en la red
`red_proyecto` que traduce `db` a la IP del contenedor de la base de datos.
Dentro del contenedor de la API, `localhost` sería el propio contenedor, por eso no funcionaría.

## Estructura

```
.
├── api/                  # Servicio 1: API Flask
│   ├── Dockerfile
│   ├── app.py
│   ├── requirements.txt
│   └── .dockerignore
├── .github/workflows/    # CI con GitHub Actions
│   └── docker-build.yml
├── docs/                 # Documento de evidencias (PDF)
├── docker-compose.yml    # Servicio 2 (db) + red + volumen
├── .env.example          # Plantilla de variables (sin secretos reales)
├── .gitignore
└── README.md
```

## Requisitos

- Docker Desktop (con Docker Compose v2+) abierto y en estado "Engine running"
- Git

## Cómo levantar los contenedores

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/BryanEspinosaPo/docker-contenedores.git
   cd docker-contenedores
   ```
2. Crear el archivo de variables de entorno (no se sube al repo):
   ```bash
   # Linux / Mac
   cp .env.example .env
   # Windows (PowerShell / CMD)
   copy .env.example .env
   ```
   Edita `.env` y cambia `POSTGRES_PASSWORD`.
3. Construir y levantar todo:
   ```bash
   docker compose up -d --build
   docker ps
   ```

> **Mac:** el Receptor AirPlay usa el puerto 5000. Pon `API_PORT=5001` en tu `.env`
> y usa `http://localhost:5001` en las pruebas (o desactiva el Receptor AirPlay).

## Probar la comunicación entre contenedores

```bash
# 1. La API resuelve la BD por NOMBRE DE SERVICIO (DNS interno de Docker)
docker compose exec api python -c "import socket; print('db ->', socket.gethostbyname('db'))"

# 2. Salud: la API consulta la BD
curl http://localhost:5000/health

# 3. Ida: la API ESCRIBE un dato en la BD
curl -X POST http://localhost:5000/notas -H "Content-Type: application/json" -d '{"texto":"hola desde docker"}'

# 4. Vuelta: la API LEE el dato desde la BD
curl http://localhost:5000/notas

# 5. Confirmar directamente en PostgreSQL
docker compose exec db psql -U app_user -d notasdb -c "SELECT * FROM notas;"

# 6. Persistencia: el dato sobrevive al reinicio gracias al volumen
docker compose down
docker compose up -d
curl http://localhost:5000/notas
```

> **Windows PowerShell:** usa `curl.exe` en lugar de `curl` y en el POST escribe
> `-d "{\"texto\":\"hola desde docker\"}"`.

## Comandos útiles para las evidencias

```bash
docker compose build
docker compose up -d
docker ps
docker network ls
docker network inspect docker-contenedores_red_proyecto   # verifica el nombre exacto con "docker network ls"
docker compose logs api
docker compose down        # detener (conserva el volumen)
docker compose down -v     # detener y borrar datos
```

## Buenas prácticas aplicadas

- Imágenes base oficiales con versión fija (`python:3.12.7-slim`, `postgres:16.4-alpine`).
- La API corre con un usuario sin privilegios (no root).
- Credenciales en `.env` (ignorado por Git); se incluye `.env.example`. Ningún secreto en el código.
- Puerto de la API configurable con `API_PORT`.
- `.dockerignore` para no copiar archivos innecesarios a la imagen.
- Volumen `datos_postgres` para persistir los datos.
- La base de datos no expone puertos al host: solo es accesible dentro de la red.
- `healthcheck` + `depends_on` para que la API espere a que la BD esté lista.
- Red propia (`red_proyecto`) y comunicación por nombre de servicio.
- CI: GitHub Actions construye las imágenes y prueba la comunicación en cada push y pull request.