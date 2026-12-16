# Laboratorio HDFS y YARN

Laboratorio de Big Data Avanzado para practicar con HDFS y YARN desplegados en contenedores Docker mediante Docker Compose. Permite levantar un clúster con NameNode, DataNode, ResourceManager, NodeManager y JobHistory Server, y probar su funcionamiento a través de sus interfaces web.

## Requisitos

- Docker y Docker Compose instalados.
- Un fichero `.env` con los valores `HADOOP_UID` y `HADOOP_GID` de tu usuario (se obtienen con `id -u` e `id -g`).

## Arrancar el laboratorio

```bash
docker compose up -d
```

Comprueba que los contenedores están en marcha:

```bash
docker compose ps
```

## Parar el laboratorio

```bash
docker compose down
```

## Interfaces web

- YARN ResourceManager: http://localhost:8088
- JobHistory Server: http://localhost:19888

Estos puertos solo son accesibles desde tu equipo (`127.0.0.1`).
EOF
