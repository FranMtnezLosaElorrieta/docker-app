# docker-app

Imagen Docker de la web biblioteca-web (Apache + PHP 8.2) para desplegarla en cualquier servidor con Docker.
Autor/a: Francisco Martínez-Losa · 2º DAW · Despliegue de Aplicaciones Web

## Requisitos

- Docker Engine
- Git

## Estructura

- `apache/Dockerfile`: imagen de la web con Apache, PHP 8.2 y la extensión pdo_mysql.
- `apache/biblioteca-web/`: la web; tiene su propio repositorio, por eso no está aquí y se clona aparte.

## Puesta en marcha

1. Clonar el repositorio con la web (submódulo):
```
git clone --recurse-submodules https://github.com/AnaFlames/biblioteca-web.git
cd biblioteca-web.git
```
2. Crear las variables a partir de las plantillas y poner las contraseñas (la del usuario, igual
en los dos archivos):
```
cp bd.env.ejemplo bd.env
cp web.env.ejemplo web.env
nano bd.env
nano web.env

```
3. Construir y levantar (la web espera a que la base de datos esté lista):
```
docker compose up -d --build
docker compose ps
```
4. Abrir `http://192.168.56.101:8090/libros.php`.
- Parar y quitar: `docker compose down` (los datos se quedan en el volumen).
- Empezar de cero (se borran los datos): `docker compose down -v`.
- Si se clonó sin `--recurse-submodules`: `git submodule update --init`.
## Versiones
- `v1.0`: Primera versión desplegable con Compose.
