### I. Introducción:
Esta documentación corresponde al segundo proyecto del curso Algoritmos y Estructuras de Datos 1, impartido bajo al Área Académica de Ingeniería en Computadores del Instituto Tecnológico de Costa Rica. Este trabajo fue desarrollado bajo el lenguaje de programación de Java. El objetivo a alcanzar es diseñar e implementar una aplicación para realizar búsquedas de texto en documentos,que utilice arboles y algoritmos de ordenamiento vistos en clase para realizar búsquedas de documentos y ordenarlas según tamaño, nombre y fecha.Así también como investigar acerca del paradigma de programación orientada a objetos y aplicar patrones de diseño.

### II. Breve descripción del problema:
Text Finder es una aplicación para realizar búsquedas de texto en documentos o en archivos .txt, .pdf y
.docx. La aplicación muestra los resultados de la búsqueda en todos los documentos y muestra al usuario el nombre del documento donde aparece la palabra que desea buscar. El usuario puede ordenar los resultados por Nombre del archivo, fecha de creación y tamaño. Los cuales utilizan los algoritmos de ordenamiento Quicksort, Bubblesort y Radixsort respectivamente.


### III. Planificación y Administración del Proyecto:

## Lista de features e historias de usuario:
* Como usuario general puedo agregar documentos a la biblioteca.
* Como usuario general puedo especificar si quiero utilizar archivos individuales o carpetas con documentos. 
* Como usuario general puedo eliminar documentos previamente agregados a la biblioteca.
* Como usuario general puedo actualizar documentos previamente agregados a la biblioteca.
* Como usuario general puedo ingresar un texto para buscar. 
* Como usuario general puedo ingresar una frase y seleccionar buscar cada palabra individual o en frase. 
* Como usuario general puedo abrir el documento en la posición donde aparecen las ocurrencias desde la aplicación.


## Distribución de historias de usuario por criticidad:
* Como usuario general puedo agregar documentos a la biblioteca.
* Como usuario general puedo ingresar un texto para buscar.
* Como usuario general puedo especificar si quiero utilizar archivos individuales o carpetas con documentos. 
* Como usuario general puedo eliminar documentos previamente agregados a la biblioteca.
* Como usuario general puedo actualizar documentos previamente agregados a la biblioteca.
* Como usuario general puedo ingresar una frase y seleccionar buscar cada palabra individual o en frase.
* Como usuario general puedo abrir el documento en la posición donde aparecen las ocurrencias desde la aplicación.



## Plan de iteraciones:
Lo primero que se hizo fue leer el proyecto detenidamente para poder entenderlo, después de eso se subrayó en tres colores los sustantivos, adjetivos y verbos para facilitar la distribución de tareas. Se entendió que la manera mas fácil de dividir el trabajo era entre la interfaz que consistía en que el usuario pudiera manipular la aplicación lo mejor posible, es decir, que pudiera agregar, eliminar archivos o folders y la lógica de las estructuras para implementar la búsqueda de las palabras o frases que el usuario quisiera buscar en los documentos que se encontraban en la base de datos. Teniendo estas dos cosas juntas, se podría implementar correctamente el ordenamiento del resultado de la búsqueda según tamaño, nombre y fecha.

## Descomposición de cada user story en tareas:
* Hacer que se puedan agregar documentos a la biblioteca.
* Hacer que se puedan especificar si el usuario quiere utilizar archivos individuales o carpetas con documentos. 
* Hacer que se puedan eliminar documentos previamente agregados a la biblioteca.
* Hacer que se puedan actualizar documentos previamente agregados a la biblioteca.
* Hacer que se pueda ingresar un texto para buscar. 
* Hacer que se pueda ingresar una frase y seleccionar buscar cada palabra individual o en frase. 
* Hacer que se puedan abrir el documento en la posición donde aparecen las ocurrencias desde la aplicación.

### IV. Diseño:
## Diagrama de clases:
![Diagram](https://user-images.githubusercontent.com/38565604/67650300-19d2b180-f902-11e9-94a6-df992ce18aa7.png)

### V. Implementación:

## Descripción de las estructuras de datos desarrolladas:

### ARBOL DE BÚSQUEDA BINARIA:

Para la base de extracción de palabras se utilizaron las bibliotecas de apache PDFBox y POI las cuales nos permiten analizar textos .pdf y .docx respectivamente, mientras que con el caso de los txt se utiliza un bufferedReader. Este arbol es un tipico arbol de busqueda binaria, implementado con nodos que sirve como estructura principal de esta aplicación. Tiene un tamaño indefinido y cada uno de sus nodos almacena un dato de tipo string, que viene siendo cada palabra del documento abierto y una referencia que es una lista del tipo ArrayList, la cual almacena el nombre,  tamaño, y fecha de creación del documento que se ha seleccionado esto con la finalidad de poder ordenar los resultados según los requerimientos del proyecto.
Además dicho arbol cuenta con los siguientes métodos:
* createTree: nos crea un sub-arbol con los parámetros asignados(palabra, peso, nombre y fecha de creación) y luego llama al siguiente que es addNode, el cual inserta un nodo en nuestro árbol y lo va balanceando mediante el método preconstruido de java compreTo, de esa manera el valor de la variable dato, si es menor al que está como raíz pasará a la derecha(inferior alfabéticamente) o en caso contrario a el lado izquierdo. 
* Tambien cuenta con los métodos de impresion inOrder, posOrder y preOrder que se ejecutan tal y como va la lógica de su estandar.
* getReference, el siguiente método nos va a devolver la fecha y hora de creación de el archivo pasado por parámetro mediante las bibliotecas java.nio.file.atribute
* El metodo buscar nos devuelve la palabra buscada en el texto solo una vez, mientras que el método imprimeBusqueda, apoyado por el método existe nos ayuda a imprimir la palabra el numero de veces que aparece una palabra dentro del documento.
 
### LINKED LIST: 
 
Esta estructura se utilizó para guardar los archivos que existen dentro de la carpeta a la cual se apendan los documentos abiertos desde la aplicación. El uso de sus métodos así como de sus apuntadores la volvieron una excelente opción para resolver dicho problema y así operar de manera eficaz dichos archivos.

## Descripción detallada de los algoritmos desarrollados:

Partiendo de que los de las estructuras ya fueron explicados(ver Text-Finder/ Descripcion de las estructuras)
se procede a describir los que no tengan que ver con estructuras como los siguientes:

### Llamada Doc y LlamadaDocx:
Este algoritmo primero abre un archivo, le da su path, extrae sus atributos y los almacena, inicia el lector, que es 
una instancia de la clase apache.poi.
Luego crea un arreglo al que se le asigna el texto leido y se le eliminan los espacios posterior a eso se itera el arreglo y se eliminan todo lo que no sean letras y se hacen todas minúsculas, y finalmente como cada posición del arreglo es una palabra, se vuelve a iterar para crear un nuevo nodo a partir de cada palabra mientras que  de una vez se va añadiendo al arbol.

### Llamada txt:
Este algoritmo inicia un archivo, le otorga un path y extrae sus atributos para almacenarlos, inicia un lector y un buffer(para segurar lectura segura) y divide todo el texto en lineas las cuales se despojan de los espacios y todo lo que no sean letras mediante la implementacion de un arreglo para luego iterarlo y meterlo al arbol.

### Llamada PDF: 
Este algoritmo se compone de dos clases, esta y LectorPdf todas instancias de apache.pdfbox inicia un archivo, extrae sus atrubutos, lo parsea y a partir de eso saca el documento a un stripper que obtiene el numero de paginas así como la inicial y final.
Luego extrae su texto mediante .getText() y lo llamamos desde la clase LlamadaPDF que le indica cual archivo abrir, toma el texto extraido por su clase compañera(lectorPDF) y lo convierte en un arreglo para quitarle espacios y caracteres distintos a letras. Finalmente añade cadapalabra como un nuevo nodo del arbol pasándole sus atributos también.

### Referencia:
Referencia,es un algoritmo que obtiene un poco de texto alrededor de la palabra buscada en el archivo.

### FolderList:
Folderlist, genera una lista con el nombres de todos los archivos .txt .pdf .docx que se encuentran en una carpeta y sus subcarpetas.

## Problemas encontrados:
No se encontraron problemas, que pudieran afectar el programa. 
### VI.Conclusión:
Se pudo lograr el objetivo principal del proyecto que fue diseñar e implementar una aplicación para realizar búsquedas de texto en documentos con el lenguaje de programación java, con el cual se pudo aplicar la búsqueda palabras o frases en documentos por medio de arboles y algoritmos de ordenamiento para tener un orden de resultados.Se pudo investigar acerca del paradigma orientado a objetos en java, para la implementación de clases, atributos y métodos. También se pudieron aplicar patrones de diseño para la solución del problema.

### VII. Bibliografía:
https://github.com/antgonto/datastructures
https://www.baeldung.com/java-copy-file
https://www.javatpoint.com/how-to-open-a-file-in-java
https://stackoverflow.com/questions/2615749/java-method-to-get-position-of-a-match-in-a-string
https://stackoverflow.com/questions/10367722/clearing-my-jframe-jpanel-in-a-new-game
https://www.guru99.com/string-contains-method-java.html
https://www.codota.com/code/java/methods/java.awt.Desktop/open
https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html
https://stackoverflow.com/questions/14676407/list-all-files-in-the-folder-and-also-sub-folders
https://stackoverflow.com/questions/14958732/how-can-i-add-the-apache-poi-library-in-eclipse-for-selenium-webdriver-project