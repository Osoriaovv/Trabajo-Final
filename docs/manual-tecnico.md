# Manual técnico

Dirigido a quien va a mantener la solución.

## 1. Arquitectura

```
 Cliente (navegador / Postman / curl)
            |  HTTP :8000
            v
   +---------------------+
   |  API FastAPI        |  contenedor api-ia (usuario appuser, uid 1001)
   |  POST /clasificar   |
   +----------+----------+
              |
      +-------+---------+
      |                 |
 Motor eco         Motor ollama --HTTP--> Ollama :11434 (en el host,
 (reglas, sin LLM)                         vía host.docker.internal)
      |                 |
      +-------+---------+
              v
   +---------------------+
   |  PostgreSQL 16      |  contenedor db-ia, :5432 (solo red interna)
   |  tabla inferencias  |  volumen pgdata
   +---------------------+
              |
              v
     Respuesta JSON (tipo y latencia)
```

| Componente | Puerto | Descripción |
|---|---|---|
| API FastAPI | 8000 (publicado) | Valida la petición, elige el motor, registra la inferencia y responde. |
| Motor eco | — | Clasificación por expresiones regulares. Línea base y respaldo sin modelo. |
| Motor ollama | 11434 (host) | Consulta el LLM local con temperatura 0 y `num_predict` 8. |
| PostgreSQL | 5432 (solo red `red-ia`) | Persistencia de las inferencias. |

## 2. Seguridad

- **Puertos expuestos:** solo el 8000 (la API). PostgreSQL no se publica al host: únicamente es alcanzable desde la red interna `red-ia`. Ollama escucha en el host y no se expone fuera de él.
- **Roles en la base de datos:**
  - `postgres` (administrador): solo se usa para inicialización, respaldos y administración. Nunca lo usa la aplicación.
  - `app_ia`: rol de la aplicación con `CONNECT`, `USAGE` en el esquema, `SELECT`/`INSERT` sobre `inferencias` y `USAGE, SELECT` sobre su secuencia. No puede `DELETE`, `UPDATE` ni `DROP`.
- **Secretos:** viven en `.env`, que está en `.gitignore` y `.dockerignore`. El repositorio solo contiene `.env.example` con valores de demostración del curso, que deben cambiarse en cualquier entorno real (la contraseña de `app_ia` también está en `db/init.sql` y debe cambiarse allí).
- **Contenedor:** corre con un usuario sin privilegios (`appuser`).
- **Si se filtra una contraseña:** 1) cambiarla de inmediato (`ALTER ROLE app_ia PASSWORD '...'`), 2) actualizar `.env` y reiniciar con `docker compose up -d`, 3) revisar `inferencias` por actividad anómala, 4) si estuvo en un commit, rotarla igualmente (el historial de Git conserva el valor) y limpiar el historial si procede.

## 3. Endpoints

| Método | Ruta | Entrada | Respuesta | Errores |
|---|---|---|---|---|
| GET | `/health` | — | `{"estado":"ok","base_datos":"ok"}` | 503 si la BD no está disponible |
| POST | `/clasificar` | JSON `{"texto": str, "motor": "eco"\|"ollama" (opcional)}` | `{motor, modelo, entrada, tipo, latencia_ms}` | 400 motor inválido; 422 cuerpo inválido; 500 si Ollama falla |
| GET | `/inferencias` | query `limite` (entero, por defecto 20) | Lista de las últimas inferencias | 422 parámetro inválido |

## 4. Modelo de datos

Tabla `inferencias`:

| Campo | Tipo | Significado |
|---|---|---|
| `id` | SERIAL, PK | Identificador consecutivo. |
| `fecha` | TIMESTAMP | Momento del registro (por defecto `NOW()`). |
| `motor` | VARCHAR(20) | `eco` u `ollama`. |
| `modelo` | VARCHAR(120) | `reglas-v1` o el modelo de Ollama usado. |
| `entrada` | TEXT | Mensaje de commit enviado. |
| `salida` | TEXT | Tipo asignado (o `desconocido`). |
| `latencia_ms` | INTEGER | Tiempo de clasificación en milisegundos. |

## 5. Respaldo y restauración

Procedimiento (probado en la semana 5):

```bash
mkdir -p backups
docker compose exec -T db pg_dump -U postgres iadb > backups/respaldo_$(date +%F).sql
# Restauración
cat backups/respaldo_AAAA-MM-DD.sql | docker compose exec -T db psql -U postgres -d iadb
```

- **Periodicidad propuesta:** diaria (y antes de cada despliegue), conservando los últimos 7 respaldos.
- **Responsable:** _COMPLETAR (integrante del equipo)_.
- Los `.sql` **no** se suben al repositorio (`backups/` está en `.gitignore`).
- Evidencia de la prueba de restauración: ver `docs/informe-tecnico.md`, sección 3.

## 6. Decisiones de diseño y limitaciones

- **Dockerfile multi-etapa:** la etapa de construcción instala dependencias y la final solo ejecuta; la imagen resultante es más pequeña y con menor superficie de ataque.
- **Usuario sin privilegios:** si el proceso se compromete, no tiene permisos de administrador dentro del contenedor.
- **Motor eco:** línea base de comparación y respaldo cuando el modelo no está disponible; no consume memoria, lo que permite desarrollar y probar en equipos de 4 GB.
- **Privilegios mínimos en BD:** la aplicación solo consulta e inserta; así un fallo o una inyección no puede borrar la tabla.
- **Healthcheck + `depends_on`:** evita que la API arranque antes de que la BD esté lista.
- **Ollama fuera de Docker:** reutiliza el modelo ya descargado en el host y evita duplicar memoria.
- **Limitaciones conocidas:** sin autenticación en la API; contraseñas de demostración en `db/init.sql`; las reglas del motor eco son simples (por defecto devuelve `chore`); los modelos pequeños tienen calidad limitada y con `OLLAMA_KEEP_ALIVE=0` la primera respuesta es lenta; se almacena el texto de entrada sin anonimizar; no hay límite de peticiones (rate limiting).
