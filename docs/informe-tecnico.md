# Informe técnico del despliegue

> **Nota para el equipo:** las secciones marcadas con _COMPLETAR_ requieren sus mediciones reales. No deje valores inventados: el instructor ejecuta la solución y compara.

## 1. Caracterización del modelo (semana 1)

| Dato | Valor |
|---|---|
| Perfil de hardware | _COMPLETAR_ |
| RAM total del equipo | _COMPLETAR_ |
| Modelo y etiqueta | _COMPLETAR_ |
| Tamaño en disco | _COMPLETAR_ |
| Latencia de 5 ejecuciones (ms) | _COMPLETAR_ |
| Latencia promedio | _COMPLETAR_ |
| RAM usada durante la inferencia | _COMPLETAR_ |
| Calidad percibida (1 a 5) | _COMPLETAR_ — justificación: _COMPLETAR_ |

## 2. Plan de pruebas (semana 4)

| ID | Tipo | Qué se verifica | Resultado esperado | Obtenido | Estado |
|---|---|---|---|---|---|
| P-01 | Funcional | GET /health responde | Código 200 y estado ok | _COMPLETAR_ | _COMPLETAR_ |
| P-02 | Funcional | POST /clasificar con motor eco | Código 200 y tipo correcto | _COMPLETAR_ | _COMPLETAR_ |
| P-03 | Funcional | Motor inválido | Código 400 | _COMPLETAR_ | _COMPLETAR_ |
| P-04 | Acceso | Rol app_ia intenta DROP TABLE | Error de permisos | _COMPLETAR_ | _COMPLETAR_ |
| P-05 | Conectividad | La API resuelve el host db | Devuelve una IP interna | _COMPLETAR_ | _COMPLETAR_ |
| P-06 | Disponibilidad | Reinicio del contenedor de BD | La API se recupera sola | _COMPLETAR_ | _COMPLETAR_ |
| P-07 | Persistencia | down y up conservan los datos | Los registros siguen existiendo | _COMPLETAR_ | _COMPLETAR_ |
| P-08 | Carga | 10 usuarios sobre el motor eco (k6) | p95 < 800 ms y errores < 5 % | _COMPLETAR_ | _COMPLETAR_ |
| P-09 | Caracterización | 10 inferencias con modelo | Promedio, mediana y p95 | _COMPLETAR_ | _COMPLETAR_ |

Cómo ejecutarlas: `pytest -v` (P-01 a P-03), `docker compose exec db psql -U app_ia -d iadb` (P-04), `tests/carga/prueba_carga.js` con k6 (P-08) y `python tests/carga/caracterizar_modelo.py` (P-09). Los comandos de P-05 a P-07 están en la guía, AA4 pasos 3 y 4.

### Análisis del cuello de botella

_COMPLETAR: compare P-08 con P-09 y explique dónde se pierde el tiempo (API, base de datos o inferencia) y por qué, usando sus números._

### Propuestas de mejora

_COMPLETAR (mínimo dos, justificadas). Opciones: mantener el modelo cargado en equipos con memoria suficiente (`OLLAMA_KEEP_ALIVE`), caché para mensajes repetidos, limitar la concurrencia hacia el modelo, usar el motor eco como filtro previo._

## 3. Respaldo y restauración (semana 5)

| Paso | Resultado |
|---|---|
| Registros antes del desastre | _COMPLETAR_ |
| Registros tras `TRUNCATE` | _COMPLETAR_ |
| Registros tras restaurar | _COMPLETAR_ |

## 4. Despliegue remoto y propuesta de escalamiento

Despliegue en el servidor del curso: _COMPLETAR (dirección, puerto asignado, resultado de `/health`)_.

Responda (máximo dos páginas):

1. ¿Qué diferencias encontraron entre el despliegue local y el remoto (rutas, puertos, secretos, permisos, disponibilidad del modelo)? _COMPLETAR_
2. ¿Qué componentes moverían a la nube y cuáles mantendrían, y por qué? _COMPLETAR_
3. ¿Dónde se ejecutaría el modelo con mil peticiones por minuto y qué costo implicaría? _COMPLETAR_
4. ¿Cómo garantizarían disponibilidad y conservación de los datos? _COMPLETAR_
5. ¿Qué consideraciones de la Ley 1581 de 2012 aplican al registrar los textos de los usuarios (finalidad, autorización, minimización, seguridad, derechos del titular)? _COMPLETAR_
