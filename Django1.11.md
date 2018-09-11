# Guia Basica de DJANGO 1.11

## INSTALACIÓN

1. Primero se instala [pip](https://pip.readthedocs.io/en/stable/installing/). Según las instrucciones, para no dejar el sistema en un estado inconsistente se recomienda seguir las instrucciones del "user":
```python
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py --user
```
2. Instalamos y creamos el **entorno virtual**:
```python
pip install virtualenv --user
virtualenv test_env
```
"**test_env**" es el nombre del entorno, este puede cambiar segun nuestro criterio.

3. Para activar el entorno, entramos a la carpeta del entorno desde consola y ponemos:
```python
cd test_env
source ./bin/activate
```
4. Con pip instalamos [DJANGO](https://www.djangoproject.com/download/), se recomienda utilizar la version LTS. En este caso utilizaremos la version LTS 1.11.
```python
pip install django==1.11
```
* Si queremos ver que nomas tenemos instalado en nuestro entornovirtual ponemos:
```python
pip freeze
```
* O si solo queremos saber la version de nuestro DJANGO ponemos:
```python
python -m django --version
```
5. Para crear proyecto de Django, desde la terminal nos ubicamos donde queremos crearlo y una vez ahi ponemos:
```python
django-admin startproject prueba1
```
6. Para verificar que todo este correcto, corremos el proyecto desde la consola, para ello debemos entrar al proyecto y digitar:
```python
python manage.py runserver
```
7. Y listo abrimos un navegador y entramos a localhost:8000

---

## MIGRACIONES

Utilizamos las migraciones para comunicar nuestro proyecto con nuestra base de datos, aplicaciones y otros que vayamos creando modelos.

### Pasos para realizar la migracion:

1. Desde la consola, debemos ubicarnos en el proyecto (debe estar sin ejecutar) y digitar:
```python
python manage.py migrate
```
2. Y Listo!

---

## SUPER USUARIO + DJANGO MANAGEMENT

Nuestro proyecto DJANGO se crea con una interfaz por defecto, para verla debemos correr nuestro proyecto desde la consola, y en nuestro navegador dirigirnos a:
```
http://localhost:8000/admin/login/?next=/admin/

```
Para crear un super usuario lo hacemos desde la consola:

1. Con el servidor detenido, y estando ubicados dentro de nuestro Proyecto digitamos:
```python
python manage.py createsuperuser
```
* Esto nos ira pidiendo el user, e-mail y el pass.

2. Volvemos a correr el servidor e intentamos loguearnos con nuestro user y pass creados recientemente y entraremos sin ningun problema!
![Interfaz Admin](../images/admin.png)

3. Para cambiar el idioma ("en" por defecto) entramos a nuestra proyecto y buscamos **settings.py**, una vez ubicado el archivo, lo abrimos y al final del mismo, buscamos y cambiamos donde la siguiente linea:
```
LANGUAGE_CODE = 'en-us'` -> `LANGUAGE_CODE = 'es'
```

**Recomendaciones:**

* Inspeccionar todas las opciones que nos da la interfaz del proyecto como el CRUD de usuarios.
* Abrir el proyecto con un editor de codigo ([VSCode](https://code.visualstudio.com/download), [Atom](https://atom.io/), [Sublime Text](https://www.sublimetext.com/))

[logoVSC]: https://user-images.githubusercontent.com/10379994/31985754-c56b8dba-b998-11e7-9705-a7f984433049.png "VSCODE"
[logoATM]: https://user-images.githubusercontent.com/10379994/31985754-c56b8dba-b998-11e7-9705-a7f984433049.png "ATOM"
[logoSUB]: https://user-images.githubusercontent.com/10379994/31985754-c56b8dba-b998-11e7-9705-a7f984433049.png "Sublime Text"

**Diferencias entre aplicacion web y sitio web**

| App Web        | Sitio Web    |
| ------------- |-------------:|
| Interactua con el USER      | No interactua con el USER |
| frontend y backend (DJANGO, RUBI, etc.)  | Solo frontend      |

---

## CREAR APLICACION

Una  aplicacion se crea para manejar funciones especificas, por ejemplo ahora crearemos una app boletin la cual solo hara cosas de boletin, si hacemos una app mensajes, esta se encargara de los mensajes.

Para crear una aplicacion, abrimos la consola, nos ubicamos dentro de nuestr proyecto y digito:
```
python manage.py startapp boletin
```
Si tenemos el proyecto abierto en un editor de codigo, nos podemos fijar que se han creado varios archivos con la extension .py, estos son archivos python, pero el mas importante, o el que mas destaca es el __init__.py .

**__init__.py** : si un directorio tiene "init" significa que ese directorio va a ser reconocido como un modulo de python.

Dentro de la aplicación, los archivos que mas usaremos son: **admin.py**, **models.py** y **views.py**.

---

## REGISTRAR APLICACIÓN

Una vez creada la aplicación, el siguiente paso es registrarla dentro del proyecto. Para ello, nos dirigimos al archivo **settings.py** y donde diga **"Installed Apps"** al final la agregamos a nuestra aplicacion. ahora se debe registrar la aplicacion creada.
![Installed Apps](../images/installed_apps.png)
**importante:** no olvidar la coma al final.

---

## CREAR MODELO

[Documentacion de Django para creacion de modelos](https://docs.djangoproject.com/en/1.11/topics/db/models/)
Como se explico anteriormente, las migraciones nos sirven para realizar las comunicaciones entre la base de datos y nuestro proyecto, y al momento de crear un modelo, estamos añadiendo una nueva tabla a nuestra base de datos.

* Para crear un modelo, dentro de la aplicación buscamos el **models.py**.
* Dentro de ese archivo crearemos nuestros modelos.
![Models.py](../images/models.png)
* **importante:** Siempre que se modifique el modelo, debemos hacer el **migrations**.

### MIGRATIONS

Son 2 los pasos para realizar el migrations, desde la consola nos ubicamos dentro del proyecto y digitamos:

1. Busca todos los cambios realizados dentro del proyecto y los empaqueta:
```
python manage.py makemigrations
```
2. Envía los cambios y comunica esas modificaciones a la base de datos del proyecto:
```
python manage.py migrate
```

![Migrations](../images/migrations_models.png)


~~~~~~~~~ Crear Objetos en el modelo ~~~~~~~~~

Crearemos objetos para guardarlos en nuestra BDD.
Una manera de hacerlo es mediante el shell de python.
Nos ubicamos dentro de nuestro proyecto y en consola digitamos: (python manage.py shell)
y hacemos una importacion de nuestro modelo: (from boletin.models import Registrado)
ahora estamos dentro del shell con el modelo importado y podemos crear variables como:
gente = Registrado.objects.all() "Eso nos va a dar un set de objetos... ahora si escribimos seguido gente 'que es la variable creada' nos dara los elementos q esten dentro de esa variable q por el momento es cero"
Ahora vamos a guardar una persona:
persona1 = Registrado.objects.create(nombre='Cesar", email='cesar@gmail.com')

#Hasta ahi estaria registrado... ahora iremos al archivo admin de nuestr proyecto

primero importamos nuestro modelo (como esta dentro de la misma aplicacion lo hacemos asi sino cambiaria el directorio):
from .models import Registrado
