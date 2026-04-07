# Dream Vacation App - Evidencias

## DockerHub Username
**DockerHub Username:** `tav07`

## Imágenes Docker subidas a DockerHub
- **Backend:** https://hub.docker.com/r/tav07/dream-vacation-backend
- **Frontend:** https://hub.docker.com/r/tav07/dream-vacation-frontend

## Repositorio GitHub
**URL:** https://github.com/Tav07/dream-vacation-app

## Modificaciones realizadas (Cédula: 1006556650 - PAR)

### Campos agregados según número de cédula par:
- `languages` - Idiomas del país (extraído de REST Countries API)
- `region` - Ya existía en el proyecto original

### Archivos modificados:
1. **backend/server.js** - Extrae el campo `languages` de la API y lo guarda en la base de datos
2. **frontend/src/App.jsx** - Muestra la columna "Languages" en la tabla
3. **init.sql** - Agrega la columna `languages` a la tabla `destinations`
4. **docker-compose.yaml** - Actualizado para usar imágenes de DockerHub

## Comandos ejecutados

```powershell
# Clonar repositorio
git clone https://github.com/jilopez-udem/Dream-Vacation-App.git

# Construir y ejecutar con docker-compose
docker-compose up -d --build

# Construir imágenes personalizadas
docker build -t tav07/dream-vacation-backend:latest ./backend
docker build -t tav07/dream-vacation-frontend:latest ./frontend

# Subir imágenes a DockerHub
docker push tav07/dream-vacation-backend:latest
docker push tav07/dream-vacation-frontend:latest

# Ejecutar con imágenes de DockerHub
docker-compose down -v
docker-compose up -d
```

## Verificación

```powershell
# Verificar contenedores corriendo
docker ps

# Probar API
curl http://localhost:3001/api/destinations
```

## Screenshots
Adjuntar capturas de:
1. Docker Desktop mostrando los 3 contenedores corriendo
2. Navegador mostrando http://localhost:3000 con el campo "Languages"
3. Terminal con docker-compose up ejecutándose exitosamente