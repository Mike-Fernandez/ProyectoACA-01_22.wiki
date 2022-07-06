# Tabla de contenidos
1. [Bases teóricas](https://github.com/Mike-Fernandez/ProyectoACA-01_22/wiki/Manual-t%C3%A9cnico#1-bases-te%C3%B3ricas)
2. [Dependencias necesarias](https://github.com/Mike-Fernandez/ProyectoACA-01_22/wiki/Manual-t%C3%A9cnico#2-dependencias-necesarias)
3. [Agregando un modelo](https://github.com/Mike-Fernandez/ProyectoACA-01_22/wiki/Manual-t%C3%A9cnico#3-agregando-un-modelo)
4. [Desarrollo de la página web](https://github.com/Mike-Fernandez/ProyectoACA-01_22/wiki/Manual-t%C3%A9cnico#4-desarrollo-de-la-p%C3%A1gina-web) 

# 1. Bases teóricas 
El modelo utilizado para nuestra aplicación web de OCR fue entrenado por medio de una NN(Neural Network) la cual en si posee tres capas diferentes las cuales son:
* **CNN(Convolutional Neural Network)**
* **RNN(Recurrent Neural Network)**
* **CTC(connectionist temporal classification)**

## CNN
La Convolutional Neural Network esta compuesta de una serie de capas, a estas se les proporciona las imágenes como input las cuales son procesadas por las primeras dos capas por un kernel de tamaño matricial 5X5 y luego por las siguientes tres capas por una matriz de tamaño 3X3. Luego se aplica la función RELU la cual es una función no lineal que ayuda a minimizar el poder de computo necesario a la hora de usar CNN impidiendo su crecimiento exponencial por un incremento o crecimiento lineal, al final de todo proceso la salida que proporciona el CNN es una matriz de tamaño 32X256, la cual sera utilizada por los siguientes procesos.

## RNN
Pare este paso se utilizó la implementación del RNN llanada Long-Short Term memory, la cual proporciona un entrenamiento más robusto que el de una RNN básica. Al finalizar se da una salida de una matriz tamaño 32X80 el cual tiene mappeadas las secuencias realizadas por el RNN. El data set utilizado para el entrenamiento de la Neural Network fue el [IAM DATASET](https://fki.tic.heia-fr.ch/databases/iam-handwriting-database) el cual nos proporciona 79 caracteres del idioma inglés, adicionalmente se necesita de un carácter mas que será utilizado por el CTC, este es el espacio en blanco.

## CTC
Al entrenar la Neural Network, al paso de CTC solo se le es dado la salida generada por el RNN, la cual es una matriz de 32X80, esta junto con el **ground truth text** y con ello este computa el **loss value**. Con ambas entradas el CTC es capaz de depurar el texto final eliminando ambigüedades como letras repetidas que en realidad no existen. una de las limitantes de este es que los textos que pueden ser reconocidos no pueden tener mas de 32 caracteres 

# 2. Dependencias necesarias

* **OpenCV para Python 4.6.0.66**
Una biblioteca de código abierto que contiene implementaciones que abarcan más de 2500 algoritmos. Además, está especializada en el sistema de visión artificial y machine learning. Su utilización principal abarca la detección de objetos y rostros, especialmente en aspectos como la seguridad, el marketing o incluso la fotografía.

* **Editdistance 0.6.0**
Implementación rápida de la distancia de edición (distancia de Levenshtein). Esta biblioteca simplemente implementa la distancia de Levenshtein con C++ y Cython.

* **path 16.4.0**
Este módulo implementa algunas funciones útiles en nombres de ruta. Para leer o escribir archivos consulta open(), y para acceder al sistema de archivos consulta el módulo os. Los parámetros de ruta puede ser pasados tanto siendo cadenas o bytes.

* **lmdb 1.3.0**
Enlace universal de Python para la base de datos LMDB 'Lightning'

* **matplotlib 3.2.1**
Matplotlib es una biblioteca completa para crear visualizaciones estáticas, animadas e interactivas en Python. Matplotlib produce cifras con calidad de publicación en una variedad de formatos impresos y entornos interactivos en todas las plataformas. Matplotlib se puede usar en secuencias de comandos de Python, el shell de Python e IPython, servidores de aplicaciones web y varios kits de herramientas de interfaz gráfica de usuario.

* **numpy 1.19.5**
Proporciona un poderoso objeto de matriz N-dimensional, funciones sofisticadas (de radiodifusión), herramientas para integrar código C/C++ y Fortran
útiles capacidades de álgebra lineal, transformada de Fourier y números aleatorios y mucho más. Además de sus usos científicos obvios, NumPy también se puede utilizar como un contenedor multidimensional eficiente de datos genéricos. Se pueden definir tipos de datos arbitrarios. Esto permite que NumPy se integre sin problemas y rápidamente con una amplia variedad de bases de datos.

* **tensorflow 2.4.0**
TensorFlow es una biblioteca de código abierto para la computación numérica y Machine Learning a gran escala. TensorFlow reúne una serie de modelos y algoritmos de Machine Learning y Deep Learning y los hace útiles mediante una metáfora común. Utiliza Python para proporcionar una práctica API para crear aplicaciones con el marco de trabajo, a la vez que ejecuta esas aplicaciones en C++ de alto rendimiento.

* **Flask 2.1.2**
Flask es un “micro” Framework escrito en Python y concebido para facilitar el desarrollo de Aplicaciones Web bajo el patrón MVC.

# 3. Agregando un modelo
Se debe descargar el modelo del [repositorio original](https://github.com/githubharald/SimpleHTR) para leer líneas denominado "Model trained on text line images", y posteriormente descomprimirse en la carpeta model

# 4. Desarrollo de la página web 
Para el desarrollo de la página web se opto por utilizar el framework [Flask](https://flask.palletsprojects.com/en/2.1.x/) ya que este es secillo de utilizar y esta escrito en python como el modelo que se utilizó.
Para el funcionamiento de este programa en el archivo programa.py se importaron las siguientes dependencias:
```python
import os
from flask import Flask, flash, request, redirect, url_for,send_from_directory, session, render_template
from werkzeug.utils import secure_filename
from main import char_list_from_file, infer
from model import DecoderType, Model
```
El siguiente código cuando este se inicializa se manda una peticion **GET** y este renderiza el formulario, luego cuando el usuario envía una imagen y presiona el botón de enviar el hace petición del método **POST** el cual puede caer en cualquiera de los 3 casos. 
* El primer caso checkea si la petición post tiene la parte del file
* El segundo checkea si el file enviado tiene un nombre vacío, si es así este el navegador le pone une.
* El ultimo caso lo que hace es checkear si el filename es valido, lo guarda y este es el archivo al cual se le aplica el modelo.
```python
@app.route('/', methods=['GET', 'POST'])
def upload_file():
    print(path)
    print(UPLOAD_FOLDER)
    if request.method == 'POST':
        if 'file' not in request.files:
            flash('No file part')
            return redirect(request.url)
        file = request.files['file']
        if file.filename == '':
            flash('No selected file')
            return redirect(request.url)
        if file and allowed_file(file.filename):
            filename = secure_filename(file.filename)
            archivo = os.path.join(app.config['UPLOAD_FOLDER'], filename)
            file.save(archivo)
            os.environ["img_file"] = archivo
            unArchivo = os.path.join(path,'uploads',filename)
            session['filepath'] = archivo
            return redirect(url_for('infer_uploads'))
    return render_template('home.html')
```
Luego con con @app.route se utiliza infer para subir el archivo que se utilizará para aplicar el modelo. El modelo busca el archivo al y luego despliega el texto predecido en la siguiente ventana de la página
```python
@app.route('/infer', methods=['GET'])
def infer_uploads():
    print("un archivo")
    print(unArchivo)
    model = Model(char_list_from_file(), DecoderType.BestPath, must_restore=True)
    archivo = session.get('filepath',None)
    texto = infer(model, archivo)
    return render_template('predicted.html', texto=texto)
```