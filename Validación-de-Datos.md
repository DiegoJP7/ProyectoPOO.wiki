# Validación de Datos
La validación de datos se puede utilizar de varias formas y también se puede aplicar de varias formas, todo esto depende del programador y de cómo quiera hacer la validación de sus datos primeramente se debe identificar el dato, por ejemplo si se espera introducir un dato de tipo entero, programador deberá validar que se introduzca un dato de tipo entero caso contrario el programador debería lanzar un mensaje al usuario diciéndole que el dato ingresado es incorrecto debido a que no es un valor entero, esto es un ejemplo de lo que se puede llegar a ser con la validación de datos

JAVA

<img width="771" alt="Captura de Pantalla 2022-06-10 a la(s) 1 08 12" src="https://user-images.githubusercontent.com/93013179/173001407-4d50fdc6-8fbf-4c5b-ae81-c19cb7a8562e.png">

La validación de datos es un tema muy importante independientemente del lenguaje de programación, en este caso la validación de datos que haremos es validar que el denominador de la fracción no sea cero, esto debido a que no existe la división para un número que sea cero, por lo cual aunque nuestro programa puede hacerlo o busquemos la manera de que pueda dividir para cero sin presentar error, estaremos cometiendo un fallo ya que realmente esto no se puede hacer de ninguna manera, otros datos que se pueden validar son los de entrada de teclado, pero en este caso como no tenemos entrada de teclado de momento vamos a omitir esta validación y trabajaremos con la que ya mencionamos

KOTLIN

<img width="491" alt="Captura de Pantalla 2022-06-10 a la(s) 12 34 03" src="https://user-images.githubusercontent.com/93013179/173120572-c300381b-e646-4bcb-bfad-704f095ee87b.png">


En este lenguaje de programación la validación de datos depende de cómo lo quiera hacer el programador, en nuestro caso en el programa de Java hemos colocado un "if", para identificar el momento en el qué el denominador sea cero, si ese es el caso se procederá a mostrar en pantalla que el denominador no puede ser cero o un número negativo

En Java utilizamos un `throw new IllegalArgumentException` para identificar el tipo de dato y su error

En Kotlin tenemos otro tipo de implementación, en este caso vamos a utilizar `require()`, éste vendría siendo el método similar al que utilizamos en Java sin embargo Suso se parece más a un While, ya que necesita que el denominador sea diferente de cero, de no ser así lanzará un mensaje al usuario que le hará saber que el denominador no puede ser cero o negativo
