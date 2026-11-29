# Clasificador de mensajes de commit

Servicio de inferencia que recibe el texto de un commit y lo clasifica como `feat`, `fix`, `docs`, `test`, `chore` o `refactor`. Usa un LLM local (Ollama) o un motor por reglas (`eco`), se expone con una API REST (FastAPI), registra cada petición en PostgreSQL, está contenerizado con Docker Compose y se valida con GitHub Actions.

> Proyecto integrador del curso complementario SENA **Implementación de Soluciones de Inteligencia Artificial** (código 21730210).

## Equipo y perfil de hardware

| Integrante | Rol |
|---|---|
| Esneider Osorio Varon | Backend e integración del LLM (API FastAPI, motores `eco`/`ollama`) |
| Jeronimo Reyes Rodriguez | Infraestructura y despliegue (Docker, Docker Compose, CI/CD) |
| Johan Alvarez Peña | Base de datos y pruebas (PostgreSQL, `tests/`, documentación técnica) |

Perfil de hardware con el que se trabajó: _COMPLETAR (A, B, C o D)_ — modelo: _COMPLETAR_.

## Requisitos mínimos

- Hardware: 4 GB de RAM, 15 GB libres en disco, virtualización habilitada.
- Windows 10 versión 2004 o superior (con WSL2 + Ubuntu 24.04) o cualquier distribución de Linux.
- Software: Git, Docker Engine y Docker Compose (los instala `setup.sh`). Ollama es opcional: sin él funciona el motor `eco`.

## Instalación paso a paso

```bash
# 1) Windows: en PowerShell como administrador (Linux: omita este paso)
wsl --install -d Ubuntu-24.04

# 2) En la terminal de Ubuntu: clonar el repositorio
git clone https://github.com/USUARIO/clasificador-commits-equipo.git
cd clasificador-commits-equipo

# 3) Instalar Docker, utilidades y Ollama (cierre y reabra la terminal al terminar)
./setup.sh

# 4) (Opcional, solo para el motor ollama) descargar el modelo de su perfil
ollama pull gemma3:270m        # Perfil C. Perfil B: qwen2.5:0.5b. Perfil A: qwen2.5-coder:1.5b

# 5) Variables de entorno
cp .env.example .env

# 6) Levantar toda la solución con un solo comando
docker compose up -d --build
```

## Cómo verificar que funciona

```bash
docker compose ps                      # db y api en estado running
curl http://localhost:8000/health      # {"estado":"ok","base_datos":"ok"}

curl -X POST http://localhost:8000/clasificar \
  -H "Content-Type: application/json" \
  -d '{"texto":"corrige el error de conexion","motor":"eco"}'

curl "http://localhost:8000/inferencias?limite=5"
```

También puede probar los tres endpoints desde http://localhost:8000/docs. Para usar el LLM envíe `"motor": "ollama"` (la primera respuesta puede tardar si el modelo debe cargarse en memoria).

Pruebas automatizadas (con la base de datos levantada): `pip install -r requirements.txt && pytest -v`.

## Estructura

```
app/main.py            API FastAPI (motores eco y ollama)
db/init.sql            Tabla inferencias y rol app_ia de privilegios mínimos
Dockerfile             Imagen multi-etapa con usuario sin privilegios
docker-compose.yml     API + PostgreSQL con healthcheck y volumen
.github/workflows/     Pipeline de CI (ruff, build, pytest)
tests/                 Pruebas funcionales y de carga (k6)
docs/                  Manual técnico e informe técnico
setup.sh / diagnostico.sh   Aprovisionamiento y reporte del entorno
```

## Solución de problemas

> **COMPLETAR:** reemplace estas filas por al menos cinco errores *reales* que les ocurrieron al equipo, con su solución. Las siguientes son las más frecuentes del curso (Anexo B de la guía) como punto de partida.

| Error | Causa | Solución |
|---|---|---|
| `permission denied ... docker daemon socket` | No se reabrió la terminal tras `usermod -aG docker` | Cerrar y volver a abrir la terminal |
| `port is already allocated` | Otro contenedor usa el puerto | `docker ps` y `docker rm -f <nombre>` |
| `psycopg2.OperationalError: connection refused` | BD no lista o host incorrecto | `docker compose ps`; dentro de Compose el host es `db` |
| `FATAL: password authentication failed` | Contraseña distinta entre `.env` y `db/init.sql` | Alinearlas y `docker compose down -v` |
| La API responde 500 con motor `ollama` | Ollama detenido o modelo no descargado | `ollama list` y `sudo systemctl status ollama` |

## Video de demostración

_COMPLETAR: enlace al video (3 a 5 minutos)._

## Documentación

- [Manual técnico](docs/manual-tecnico.md)
- [Informe técnico](docs/informe-tecnico.md)
