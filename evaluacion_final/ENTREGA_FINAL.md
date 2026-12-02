# Entrega final: ETL con Airflow y PostgreSQL

## Objetivo

Desplegar con Docker Compose un flujo de datos sencillo, orquestado por
Apache Airflow:

```text
CSV → DAG de Airflow (extraer, transformar y cargar) → PostgreSQL
```

La práctica es individual. El trabajo principal es ejecutar la ETL en Compose,
comprobar los datos y explicar cómo resolviste el fallo inicial. Al final harás
dos ejercicios breves: construir una imagen propia y arrancar Airflow con ella
en Minikube. No necesitas una API de datos ni Adminer.

## Aplicación

El proyecto carga un CSV con productos y precios. El DAG debe:

1. **Extraer** las filas de `data/productos.csv`.
2. **Transformar** el nombre del producto (quitar espacios y ponerlo en
   mayúsculas) y calcular el precio con un 21 % de IVA.
3. **Cargar** los resultados en la tabla `productos` de la base `datos` de
   PostgreSQL.

El repositorio inicial incluye el DAG, el CSV, el script de inicialización de
PostgreSQL y un `docker-compose.yml`. Parte de la configuración está mal a
propósito: investiga el comportamiento y corrígela. No se indica qué línea
debes cambiar.

## Ejercicios

### 1. Preparar el repositorio

- Copia el contenido de `proyecto-airflow/` a un repositorio propio de GitHub.
- Revisa los archivos y completa `README.md`, `COMANDOS.md` y `FALLOS.md`.
- Copia `.env.example` a `.env` y utiliza una contraseña local de prueba.
- Comprueba que `.env` está excluido de Git.

### 2. Revisar Docker Compose

- Comprueba la configuración con `docker compose config -q`.
- Identifica los servicios y explica para qué sirven.
- Revisa la conexión de Airflow a su base de metadatos y la conexión que usa
  el DAG para guardar resultados.
- Comprueba que PostgreSQL tiene un volumen con nombre y una comprobación de
  estado.
- Diagnostica y corrige el fallo intencionado de configuración.

### 3. Arrancar Airflow y ejecutar el DAG

- Arranca los servicios con `docker compose up -d`.
- Revisa su estado y los logs.
- Abre Airflow en `http://localhost:8082`.
- Ejecuta manualmente el DAG `etl_productos`.
- Comprueba que sus tareas de extracción, transformación y carga terminan
  correctamente.

### 4. Verificar los resultados

Consulta PostgreSQL desde el contenedor:

```bash
docker compose exec postgres psql -U airflow -d datos \
  -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"
```

Verifica que los nombres están normalizados y que los precios incluyen el
21 % de IVA. Ejecuta el DAG otra vez y comprueba qué sucede con el número de
filas.

### 5. Comprobar persistencia

- Anota el número de filas de la tabla.
- Ejecuta `docker compose down` y vuelve a arrancar con
  `docker compose up -d`.
- Vuelve a consultar la tabla y demuestra que los datos siguen disponibles.
- No uses `docker compose down -v` hasta haber guardado la evidencia: ese
  comando elimina el volumen y las bases de datos.

### 6. Construir una imagen de Airflow

Completa el [Dockerfile](./proyecto-airflow/Dockerfile) con dos instrucciones
`COPY`: una para el DAG y otra para el CSV. Usa la imagen oficial de Airflow
que ya figura en el archivo. Construye `airflow-etl:1.0` y comprueba que los
dos archivos están dentro de la imagen, sin montar carpetas. No hace falta
instalar dependencias, cambiar Compose ni publicar la imagen.

### 7. Arrancar Airflow en un Deployment local

Carga la imagen del ejercicio anterior en Minikube y aplica el
[manifiesto incluido](./proyecto-airflow/k8s/airflow-deployment.yaml). Comprueba
que hay una réplica lista y abre la interfaz con `kubectl port-forward`. Basta
con ver el DAG `etl_productos` en la lista: **no lo ejecutes en Kubernetes**.
Este Deployment usa SQLite interno para los metadatos de Airflow; la ETL y
PostgreSQL se quedan en Compose. No necesitas crear un Service ni un volumen.

La [guía de trabajo](./GUIA_TRABAJO.md) incluye los comandos de los dos ejercicios.

## Entrega obligatoria

Un repositorio de GitHub con:

- `docker-compose.yml`, `.env.example`, `.gitignore`, el DAG, el CSV y el
  script SQL de inicialización.
- El `Dockerfile` completado, `.dockerignore` y `k8s/airflow-deployment.yaml`.
- Un `README.md` que permita preparar y arrancar el proyecto desde cero.
- `COMANDOS.md` con los comandos ejecutados, su objetivo y resultados.
- `FALLOS.md` con síntoma, diagnóstico, causa, solución y verificación.
- Evidencias de una ejecución correcta del DAG, la consulta de datos y la
  persistencia después de reiniciar Compose.
- Evidencia de los dos archivos dentro de la imagen, del Deployment `1/1`
  y del DAG visible en Airflow mediante `port-forward`.
- Commits descriptivos que muestren el avance por fases.

No subas `.env`, contraseñas reales, tokens ni credenciales personales. La
entrega será por el medio y en la fecha que indique el docente; incluye la URL
del repositorio y comprueba que el docente puede acceder.

## Evaluación — 100 puntos

| Criterio | Puntos | Qué se evalúa |
|---|---:|---|
| Despliegue y funcionamiento | 35 | ETL y persistencia en Compose (25), construcción y verificación de la imagen (5), y Deployment local con el DAG visible (5). |
| Diagnóstico y corrección | 25 | Detectas el fallo inicial, identificas su causa y demuestras la corrección. |
| Explicación | 20 | Explicas el flujo, las tareas del DAG, la conexión entre servicios y el volumen. |
| Documentación y entrega | 20 | README reproducible, comandos, fallos, evidencias, commits y ausencia de secretos. |

Se valora que entiendas lo que ejecutas, no solo que consigas que funcione.
