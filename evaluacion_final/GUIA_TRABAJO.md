# Guía breve de trabajo

## Estructura inicial

`proyecto-airflow/` contiene los archivos que debes copiar a tu repositorio:

```text
proyecto-airflow/
├── .env.example
├── .gitignore
├── .dockerignore
├── Dockerfile
├── docker-compose.yml
├── README.md
├── COMANDOS.md
├── FALLOS.md
├── dags/
│   └── etl_productos.py
├── data/
│   └── productos.csv
├── k8s/
│   └── airflow-deployment.yaml
├── postgres-init/
│   └── 01-crear-base-datos.sql
└── evidencias/
```

## Pasos

1. Crea un repositorio vacío en GitHub y copia dentro todo el contenido de
   `proyecto-airflow/`.
2. Copia `.env.example` a `.env`:

   ```bash
   cp .env.example .env
   ```

   En PowerShell:

   ```powershell
   Copy-Item .env.example .env
   ```

   Usa solo valores locales de prueba y no subas `.env`.
3. Revisa `docker-compose.yml`. Valida su sintaxis:

   ```bash
   docker compose config -q
   ```

4. Levanta el stack y espera a que Airflow esté disponible:

   ```bash
   docker compose up -d
   docker compose ps
   docker compose logs --tail=100 airflow
   ```

5. Abre `http://localhost:8082`, localiza `etl_productos` y ejecútalo
   manualmente. Si no aparece o falla, revisa los logs de Airflow.
   Si la interfaz solicita credenciales, consulta los logs de arranque de
   Airflow para obtener las credenciales locales generadas.
6. Comprueba los resultados:

   ```bash
   docker compose exec postgres psql -U airflow -d datos \
     -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"
   ```

7. Repite la ejecución del DAG y anota el resultado. Después comprueba la
   persistencia con `docker compose down` y `docker compose up -d`.

## Ejercicio 6 — Construir la imagen

Desde la raíz del proyecto, completa el `Dockerfile` añadiendo dos
instrucciones `COPY`. Copia `dags/etl_productos.py` a
`/opt/airflow/dags/etl_productos.py` y `data/productos.csv` a
`/opt/airflow/data/productos.csv`. Usa la forma `COPY origen destino`.

Construye la imagen y comprueba los dos archivos sin iniciar Airflow ni
montar carpetas:

```bash
docker build -t airflow-etl:1.0 .
docker run --rm --entrypoint ls airflow-etl:1.0 /opt/airflow/dags/etl_productos.py /opt/airflow/data/productos.csv
```

## Ejercicio 7 — Un Deployment en Minikube

Necesitas `minikube` y `kubectl` instalados. Arranca Minikube con Docker,
carga la imagen local y aplica el manifiesto proporcionado:

```bash
minikube start --driver=docker
minikube image load airflow-etl:1.0
kubectl --context=minikube apply -f k8s/airflow-deployment.yaml
kubectl --context=minikube rollout status deployment/airflow-etl --timeout=180s
kubectl --context=minikube get deployment airflow-etl
```

Cuando veas `1/1` en `READY`, deja este comando abierto en la terminal:

```bash
kubectl --context=minikube port-forward deployment/airflow-etl 8083:8080
```

Abre [http://localhost:8083](http://localhost:8083) y comprueba que aparece
`etl_productos`. Airflow puede tardar un poco más en listar el DAG que en
abrir la interfaz. **No lances el DAG aquí**: este ejercicio no incluye
PostgreSQL. El puerto `8083` es distinto del `8082` de Compose.

Completa `README.md`, `COMANDOS.md` y `FALLOS.md`. Guarda las evidencias de
los tres bloques en `evidencias/` y realiza commits descriptivos.

## Ficheros que debes revisar

- `docker-compose.yml`: define Airflow y PostgreSQL. Investiga el problema de
  conexión que contiene y corrígelo.
- `dags/etl_productos.py`: contiene las tareas de extracción,
  transformación y carga.
- `data/productos.csv`: datos de entrada; no cambies sus columnas.
- `postgres-init/01-crear-base-datos.sql`: crea la base `datos` la primera vez
  que se inicializa el volumen.
- `.env.example`: valores de ejemplo; personaliza `.env`, que está ignorado.
- `Dockerfile`: completa las dos instrucciones `COPY`.
- `k8s/airflow-deployment.yaml`: está listo para usar; identifica la imagen
  y el número de réplicas.

El SQL de `postgres-init` solo se ejecuta cuando PostgreSQL inicializa un
volumen vacío. No borres el volumen para intentar corregir un problema sin
haber guardado antes los datos y las evidencias.

## Parar y limpiar

```bash
docker compose down
```

Esto conserva las bases de datos. Para borrar también los datos se usa
`docker compose down -v`; hazlo solo al terminar y cuando ya no necesites la
evidencia de persistencia.

Para limpiar el ejercicio de Kubernetes, cierra `port-forward` con
`Ctrl+C` y elimina solo el Deployment de la práctica:

```bash
kubectl --context=minikube delete -f k8s/airflow-deployment.yaml
```
