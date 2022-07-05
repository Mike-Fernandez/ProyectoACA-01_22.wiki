# Tabla de contenidos

# 1. Bases teoricas 
El modelo utilizado para nuestra aplicacion web de OCR fue entrenado por medio de una NN(Neural Network) la cual en si posee tres capas diferentes las cuales son:
* **CNN(Convolutional Neural Network)**
* **RNN(Recurrent Neural Network)**
* **CTC(connectionist temporal classification)**

## CNN
La Convolutional Neural Network esta compuesta de una serie de capas, a estas se les proporciona las imagenes como input las cuales son procesadas por las primeras dos capas por un kernel de tamaño matricial 5X5 y luego por las siguientes tres capas por una matriz de tamaño 3X3. Luego se aplica la función RELU la cual es una funcion no lineal que ayuda a minimizar el poder de computo necesario a la hora de usar CNN impidiendo su crecimiento exponencial por un incremento o crecimiento lineal, al final de todo proceso la salida que proporciona el CNN es una matriz de tamaño 32X256, la cual sera utilizada por los siguientes procesos.

## RNN
Pare este paso se utilizó la implementacion del RNN llanada Long-Short Term memory, la cual prociona un entrenamiento mas robusto que el de una RNN básica. Al finalizar se da una salida de una matriz tamaño 32X80 el cual tiene mappeadas las secuencias realizadas por el RNN. El data set utilizado para el entrenamiento de la Neural Network fue el [IAM DATASET](https://fki.tic.heia-fr.ch/databases/iam-handwriting-database) el cual nos proporciona 79 caracteres del idioma inglés, adicionalmente se necesita de un caracter mas que será utilizado por el CTC, este es el espacio en blanco.

## CTC
Al entrenar la Neural Network, al paso de CTC solo se le es dado la salida generada por el RNN, la cual es una matriz de 32X80, esta junto con el **ground truth text** y con ello este computa el **loss value**. Con ambas entradas el CTC es capaz de depurar el texto final eliminando abiguedades como letras repetidas que en realidad no existen. una de las limitantes de este es que los textos que pueden ser reconocidos no pueden tener mas de 32 caracteres 

# 2. Dependencias necesarias

* OpenCV para Python 4.6.0.66
Se instala con el comando "pip install opencv-python"

* editdistance 0.6.0
Se instala con el comando "pip install editdistance"
Microsoft Visual C++ 14.0+ es requerido. 
Se debe instalar en "Microsoft C++ Build Tools": https://visualstudio.microsoft.com/visual-cpp-build-tools/

* path 16.4.0
Se instala con el comando "pip install path"

* lmdb 1.3.0
Se instala con el comando "pip install lmdb"

* matplotlib 3.2.1
Se instala con el comando "pip install matplotlib==3.2.1"

* numpy 1.19.5
Se instala con el comando "pip install numpy==1.19.5"

* tensorflow 2.4.0
Se instala con el comando "pip install tensorflow"

* Flask 2.1.2
Se instala con el comando "pip install Flask"

# 3. Agregando un modelo
Se debe descargar el modelo del repositorio originial para leer líneas denominado "Model trained on text line images", y posteriormente descomprimirse en la carpeta model

# 4. Desarrollo de la página web 


