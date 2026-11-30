# Practica 1: despliegue multitenant con Nginx

## 1. Levantar el escenario con Docker

Creo el `docker-compose.yml` con el contenedor `daw` , el puerto 80 y la red `red-daw` con los nombres `planes.daw` y `puertos.daw` lo arranco con `docker compose up -d` y compruebo con `docker ps` que los dos contenedores estan encendidos

![Captura 1](capturas/captura1.png)

## 2. Descargar las dos webs

Dentro del contenedor instalo Nginx y Git y clono cada web en su carpeta y compruebo que las dos tienen su `index.html`

![Captura 2](capturas/captura2.png)

## 3. Activar las dos webs

Creo un archivo de configuración para cada web en `sites-available` las activo con un enlace en `sites-enabled` y borro la web `default` solo quedan las mias

![Captura 3](capturas/captura3.png)

## 4. Comprobar la configuración

`nginx -t` revisa que no haya errores de escritura

![Captura 4](capturas/captura4.png)

## 5. Arrancar Nginx

Arranco Nginx y compruebo con `ss` que esta escuchando en el puerto 80

![Captura 5](capturas/captura5.png)

## 6. Prueba con curl

Desde mi PC, las dos webs responden `200 OK`

![Captura 6](capturas/captura6.png)

Misma dirección (`127.0.0.1`), pero cambiando el nombre (`Host`) Nginx devuelve una web distinta, primero RunDash y despues Puertos Miticos

![Captura 7](capturas/captura7.png)

## 7. Las webs en el navegador

Desde el Firefox de Docker (`localhost:5800`):

**planes.daw --> RunDash**

![Captura 8](capturas/captura8.png)

**puertos.daw --> Puertos Miticos**

![Captura 9](capturas/captura9.png)

## 8. Registro de visitas (access.log)

Cada visita queda apuntada, las paginas que existen dan `200` y la que no existe da `404`

![Captura 10](capturas/captura10.png)
