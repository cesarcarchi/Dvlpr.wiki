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
! [Interfaz Admin] (../images/ admin.png)

3. Para cambiar el idioma ("en" por defecto) entramos a nuestra proyecto y buscamos **settings.py**, una vez ubicado el archivo, lo abrimos y al final buscamos y cambiamos donde este:
```
LANGUAGE_CODE = 'en-us'` -> `LANGUAGE_CODE = 'es'
```

**Recomendaciones:**

* Inspeccionar todas las opciones que nos da la interfaz del proyecto como el CRUD de usuarios.
* Abrir el proyecto con un editor de codigo ([VSCode](https://code.visualstudio.com/download), [Atom](https://atom.io/), [Sublime Text](https://www.sublimetext.com/))

[logoVSC]: https://user-images.githubusercontent.com/10379994/31985754-c56b8dba-b998-11e7-9705-a7f984433049.png "VSCODE"
[logoATM]: https://user-images.githubusercontent.com/10379994/31985754-c56b8dba-b998-11e7-9705-a7f984433049.png "ATOM"
[logoSUB]: https://user-images.githubusercontent.com/10379994/31985754-c56b8dba-b998-11e7-9705-a7f984433049.png "Sublime Text"


| App Web        | Sitio Web    |
| ------------- |-------------:|
| Interactua con el USER      | No interactua con el USER |
| frontend y backend   | Solo frontend      |
---

~~~~~~~~~ Eso es todo lo que hago en este proyecto de aqui creo la aplicacion boletin ~~~~~~~~~

Recomendacion: abrir el proyecto en un editor de codigo (VSCode, atom, etc).
Diferencia entre app web y sitio web
Sitio web : puede ser escrito solo en html
App Web: es para interactuar con el user... con backend y frontend.

~~~~~~~~~Crear Aplicacion dentro de nuestro Proyecto ~~~~~~~~~

CREO APP: dentro del proyecto creo una aplicacion con: (python manage.py startapp boletin)
#Abrimos boletin en el editor se puede observar que tiene archivos .py pero el q mas destaca es __init__.py
# __init__.py : si un directorio tiene "init" significa que ese directorio va a ser reconocido como un modulo de python

Admin, modes y views sera donde mas se trabajara.
ahora se debe registrar la aplicacion creada.

~~~~~~~~~ Registrar Aplicacion dentro del proyecto ~~~~~~~~~

Se la registra en el settings.py del proyecto, asiq lo abrimos con el editor.
dentro del archivo buscamos "Installed Apss" y la anadimos al final "recordar la coma al final"

~~~~~~~~~ Creando un Modelo ~~~~~~~~~

Documentacion models Django: (https://docs.djangoproject.com/en/1.11/topics/db/models/)
Con los migrations comunicamos nuestro proyecto con la base de datos
Con los modelos creaos tablas en nuestra base de datos para guardar obejtos y todos sus atributos
# Entramos a nuestra aplicacion y buscamos models.py
# Dentro creamos nuestro primer modelo para la base de datos
# Siempre q modifiquemos el modelo debemos hacer el migrations
(VER EL MODELS.PY)
Ahora haremos el migrations, son 2 pasos: (cerraoms el servidor)
1. python manage.py makemigrations (busca todos los cambios realizados y los empaqueta para la migracion)
2. python manage.py migrate (comunica esas modificaciones a la bdd)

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
