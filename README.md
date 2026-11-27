# E-commerce — Docker Multi-stage y optimización

Proyecto de comercio electrónico desarrollado con Next.js, Laravel y MySQL, preparado para ejecutarse mediante Docker Compose.

## 1. Arquitectura

La aplicación está organizada en cuatro servicios:

| Servicio | Tecnología | Función |
|---|---|---|
| Frontend | Next.js | Interfaz de usuario |
| Backend | Laravel + PHP-FPM | API REST y lógica de negocio |
| Servidor web | Nginx | Recibe peticiones HTTP y las dirige a Laravel |
| Base de datos | MySQL 8.0 | Persistencia de datos |

### Flujo de comunicación

1. El usuario accede al frontend mediante el puerto 3000.
2. Next.js realiza solicitudes a la API mediante Nginx.
3. Nginx recibe las peticiones y las envía a PHP-FPM.
4. Laravel procesa las solicitudes y consulta MySQL.
5. MySQL almacena los datos en un volumen persistente.

## 2. Estructura del proyecto

```text
ecommerce/
├── ecommerce-frontend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── ...
├── ecomerce-api/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── ...
├── docker/
│   └── nginx/
│       ├── Dockerfile
│       └── default.conf
├── .env.example
├── .gitignore
└── docker-compose.yml
```

## 3. Optimización de imágenes Docker

### Frontend — Next.js

Se utiliza una construcción multi-stage de tres etapas:

- **deps:** instala dependencias reproducibles mediante `npm ci`.
- **builder:** compila la aplicación con `npm run build`.
- **runner:** contiene únicamente los archivos necesarios para ejecutar la aplicación en producción.

Se utiliza `output: "standalone"` para reducir los archivos incluidos en la imagen final.

### Backend — Laravel

Se utilizan tres etapas:

- **base:** instala PHP-FPM y las extensiones necesarias.
- **dependencies:** instala dependencias de producción mediante Composer.
- **production:** copia el código y las dependencias necesarias para ejecutar Laravel.

Se configura PHP-FPM para ejecutarse con el usuario sin privilegios `www-data`.

### Nginx

Se utiliza una imagen ligera basada en Alpine y una configuración personalizada para dirigir las peticiones PHP al servicio backend.

## 4. Optimización de capas y caché

Los Dockerfiles separan la instalación de dependencias del código fuente.

En Next.js se copian primero `package.json` y `package-lock.json`, y después se ejecuta `npm ci`.

En Laravel se copian primero `composer.json` y `composer.lock`, antes de instalar las dependencias.

Esta organización permite aprovechar la caché de Docker cuando los archivos de dependencias no cambian.

Los archivos `.dockerignore` evitan copiar elementos innecesarios como `node_modules`, `vendor`, `.next`, archivos de entorno y repositorios Git.

## 5. Variables de entorno

El archivo `.env.example` contiene las variables necesarias para configurar los servicios.

Para preparar el entorno:

1. Copiar `.env.example` como `.env`.
2. Configurar las contraseñas de MySQL.
3. Configurar la clave `APP_KEY` de Laravel.
4. Completar las credenciales de Stripe cuando sean necesarias.

No se deben subir archivos `.env` reales al repositorio.

## 6. Ejecución

Con Docker y Docker Compose instalados, desde la raíz del proyecto:

```bash
docker compose up --build
```

Para ejecutar los servicios en segundo plano:

```bash
docker compose up --build -d
```

Para detener los servicios:

```bash
docker compose down
```

Para consultar los registros:

```bash
docker compose logs -f
```

## 7. Puertos y persistencia

| Servicio | Puerto |
|---|---|
| Frontend | 3000 |
| Nginx | 8000 |
| PHP-FPM | 9000 (red interna) |
| MySQL | 3306 (red interna) |

Los datos de MySQL se almacenan en el volumen persistente `mysql_data`.

## 8. Seguridad

- Se utilizan variables de entorno para las credenciales.
- Los archivos `.env` reales están excluidos de Git.
- El frontend y Laravel se ejecutan con imágenes de producción.
- El contenedor final de Next.js utiliza un usuario sin privilegios.
- Laravel utiliza el usuario `www-data`.
- MySQL no expone su puerto directamente al anfitrión.

## 9. Estado de validación

La configuración de Dockerfiles, Docker Compose, Nginx y variables de entorno está preparada para su validación en un entorno compatible con Docker.

La construcción y ejecución de los contenedores deben verificarse en dicho entorno antes de considerar la solución completamente probada.