## DockerFile

Se tiene el siguiente dockerfile:
```
FROM openjdk:21-slim
COPY . /usr/src/myapp
WORKDIR /usr/src/myapp
CMD ./mvnw spring-boot:run
```

En este se copian los archivos de la aplicacion a la carpeta /usr/src/myapp despues se establece esa misma carpeta como directorio de trabajo, finalmente se establece el comando para iniciar el contenedor "./mvnw spring-boot:run" este utiliza el maven-wrapper para poder ejecutar el proyecto desde una instalacion donde maven no esta presente.
Las imagenes se encuentran en este repositorio: [docker pull api-springboot:0.3](https://hub.docker.com/repository/docker/sebatihm/api-springboot/general)

## Docker Compose:
En esta rama las variables en el archivo application.properties ubicado en el paquete main ya estan configuradas para hacer referencia a contenedores de docker en una misma red.
```
version: '1'

services:
  db:
    image: postgres:16.0
    container_name: db
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: my-postgres-db-pwd
      POSTGRES_DB: copsbootdb
    volumes:
      - postgres-data:/var/lib/postgresql/data

  identity:
    image: quay.io/keycloak/keycloak:22.0.1
    container_name: keycloak
    command: "start-dev --import-realm"
    ports:
      - "8180:8080"
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin-secret
      KC_HEALTH_ENABLED: "true"
      KC_METRICS_ENABLED: "true"
    volumes:
      - ./realm-export.json:/opt/keycloak/data/import/realm-export.json:ro
    depends_on:
      - db


  app:
    image: sebatihm/api-springboot:0.3
    container_name: springboot-app
    ports:
      - "8080:8080"
    depends_on:
      - db
      - identity

volumes:
  postgres-data:

```

## Funcionamiento 
Simplemente se ejecuta el comando:
*  docker-compose -f docker-prod.yaml up

El cual hace que se ejecuten los contenedores en el dockerfile:
