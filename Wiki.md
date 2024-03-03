## Descripción

En este proyecto se deberá desarrollar la aplicación Web con las funcionalidades mencionadas. La
aplicación web deberá ser desarrollada en el lenguaje de programación Python y el framework.

La aplicación deberá tener como mínimo tres componentes para su ejecución en un entorno local (en
servidores propios): Sistema Operativo Ubuntu Server 20.04 LTS, el servidor web Nginx y Gunicorn, y como
motor de base de datos PostgreSQL o MySQL. El servidor web debe estar en capacidad de manejar
solicitudes de forma concurrente.

## Requerimientos

1. **Máquina Virtual en AWS Academy:**
   - Una máquina virtual como servidor único, aprovisionada en AWS Academy.
   - Especificaciones técnicas:
     - 2 vCPU
     - 2 GiB RAM
     - 20 GiB de almacenamiento

2. **Despliegue de Componentes:**
   - Despliegue de todos los componentes requeridos por la aplicación. Esto puede incluir servidores como Gunicorn, Uvicorn e incluso Nginx.

3. **Frameworks y Librerías:**
   - Python 3.10 o superior.
   - Fast API o Flask: Frameworks web.
   - SQLAlchemy: ORM SQLAlchemy, mapeador relacional de objetos que simplifica la interacción con una base de datos SQL.
   - Celery: Biblioteca de Python para gestionar colas de tareas distribuidas.
   - Redis o RabbitMQ: Servicios de mensajería que actúan como intermediarios.
   - JWT: Uso de JSON Web Tokens (JWT) para proteger las vistas.
   - Werkzeug: Biblioteca completa de aplicaciones web WSGI.
   - PostgreSQL o MySQL: Motor open source de base de datos SQL.
   - Gunicorn o Uvicorn: Servidor HTTP WSGI para Python y ambientes Unix.
   - Nginx (opcional): Servidor web HTTP de código abierto. Ofrece servicios como proxy inverso, balanceador de carga HTTP y proxy de correo electrónico para IMAP, POP3 y SMTP. Se utiliza en conjunto con Gunicorn o Uvicorn para desplegar en producción aplicaciones web en Python.

4. **Actividades y labores para entregar:**
   - Implementar una API Rest completa con todos sus endpoints.
   - Implementar un frontend. Utilizar la tecnología de su preferencia para el frontend. Para nuestra aplicación seleccionamos **React**.
   - Desplegar la aplicación utilizando contenedores y Docker Compose.
   - Proporcionar colecciones y documentación en Postman para facilitar la interacción y pruebas con la API Rest.
   - Desarrollar una aplicación que permita convertir documentos a formato PDF, partiendo de archivos en formatos DOCX, PPTX, XLSX y ODT.
   - Video de sustentación de la solución.

## Archivos

### Diagrama de Despliegue

![_Figura 1. Diagrama de despliegue._](https://github.com/JuanDiegoGonzalez/Proyecto_Cloud_Grupo2/blob/main/docs/Despliegue.jpg)

La arquitectura de Software es bastante sencilla. En primera instancia, el usuario se conecta a internet y por medio de la IP pública de la instancia EC2 de AWS donde puede acceder al servicio de Frontend de la aplicación. Este servicio, a su vez se alimenta del servicio de Backend que se encuentra involucrado con otros tres servicios: la base de datos de PostgreSQL, Redis y Celery. Redis y Celery son quienes permiten el funcionamiento asincrónico del backend, siendo Redis el Message Broker al cuál se suscribe Celery, el cual posteriormente inicia los Workers necesarios para procesar los archivos y actualizar la base de datos de PostgreSQL. De manera paralela, el Backend tiene una conexión directa con la base de datos para poder extraer la información de manera rápida y enviarla al cliente en el Frontend. Los archivos originales y procesados en PDFs se almacenan en una carpeta en el Backend, por lo que dichos archivos se encuentran en el volumen donde se clona el repositorio de la instancia EC2.

### Pasos para Ejecutar la Aplicación

1. Clonar el repositorio `https://github.com/JuanDiegoGonzalez/Proyecto_Cloud_Grupo2`
2. Desde una terminal, en la carpeta raíz del repositorio, ejecutar los comandos:
   - `docker-compose build`
   - `docker-compose up –d`
3. Ingresar a la ruta: `http://localhost:3000/`

> [!WARNING]  
> **NOTA:** Si la página no carga, o si aparece el error `This page isn’t working. localhost didn’t send any data. ERR_EMPTY_RESPONSE`, esperar unos segundos mientras se termina de ejecutar el Frontend.
