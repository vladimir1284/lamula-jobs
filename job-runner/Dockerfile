# Imagen del runner (F1): el ORPG de producción más el pipeline y el CLI, solo en capas encima.
# No modifica el build del ORPG y NO se comparte fuera de nuestra infraestructura
# (docs/referencia/licencia.md).
#
#   docker build -f job-runner/Dockerfile \
#     --build-context pipeline=../nexrad-l3-pipeline -t job-runner:f2 .
#   docker run -d --name job --hostname orpg-job --stop-timeout 30 -v "$PWD/f0-run:/data" job-runner:f2
#
# `--hostname orpg-job` es obligatorio: tcp.conf (enlace 1 de nbtcp) lleva ese nombre y el
# runner usa el hostname del contenedor como último argumento de nbtcp.
ARG BASE=orpg-prod:b24
FROM ${BASE}

USER root
# La base trae Python 3.6; el runner usa 3.7+ y el pipeline pide >=3.12 (lo trae uv).
RUN dnf -y install python3.11 python3.11-pip && dnf clean all \
 && python3.11 -m pip install --no-cache-dir uv

ENV UV_PYTHON_INSTALL_DIR=/opt/python UV_PROJECT_ENVIRONMENT=/opt/pipeline/.venv UV_LINK_MODE=copy UV_PYTHON=3.12
COPY --from=pipeline pyproject.toml uv.lock README.md /opt/pipeline/
COPY --from=pipeline ingest /opt/pipeline/ingest
COPY --from=pipeline db /opt/pipeline/db
RUN cd /opt/pipeline && uv sync --frozen --no-dev \
 && printf '#!/bin/sh\nexec /opt/pipeline/.venv/bin/l3proc "$@"\n' > /usr/local/bin/l3proc \
 && printf '#!/bin/sh\nexec python3.11 -I -m runner "$@"\n' > /usr/local/bin/runner \
 && chmod 755 /usr/local/bin/l3proc /usr/local/bin/runner \
 && chmod -R a+rX /opt/pipeline /opt/python

COPY runner /usr/lib/python3.11/site-packages/runner
# Bucle del runner (F2): corre con el Python del pipeline, que ya trae psycopg y boto3.
COPY jobs/lamula_jobs /opt/jobs/lamula_jobs
RUN printf '#!/bin/sh\nPYTHONPATH=/opt/jobs exec /opt/pipeline/.venv/bin/python -m lamula_jobs.worker "$@"\n' > /usr/local/bin/jobs-worker \
 && chmod 755 /usr/local/bin/jobs-worker && chmod -R a+rX /usr/lib/python3.11/site-packages/runner /opt/jobs

# Supervisor del worker: se lanza con `docker exec -d <c> jobs-supervisor` (el ENTRYPOINT ignora el CMD)
COPY --chmod=755 job-runner/supervisor.sh /usr/local/bin/jobs-supervisor
# Arranque en Swarm: ORPG + supervisor en un solo proceso padre (ver el propio script).
COPY --chmod=755 job-runner/arrancar.sh /usr/local/bin/arrancar.sh

# Configuración de nbtcp y RPS list (F0): enlace 1 cm_tcp, tcp.conf con orpg-job, LR 1536000 (D11)
COPY --chown=orpg:orpg job-runner/cfg/comms_link.conf job-runner/cfg/tcp.conf job-runner/cfg/rps_lamula.list /home/orpg/cfg/

# /data es el volumen del worker (staging, productos, logs). Un volumen con nombre vacío copia el dueño de este
# directorio al montarse por primera vez; sin él nace de root y el worker (orpg) no puede escribir.
RUN mkdir -p /data && chown orpg:orpg /data

USER orpg
