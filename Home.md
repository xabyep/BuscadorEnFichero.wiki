Este programa lo que hace es extraer líneas texto de un fichero que coincidan con la información buscada. Dado un fichero origen, busca en ese fichero un texto específico o bien, busca varios textos que se encuentre en otro fichero. El resultado de la búsqueda se guarda en un fichero para que luego podamos consultarlo.

El programa es un .jar que se ejecuta clicando sobre él, ya que tiene una ventana gráfica que nos facilita el proceso (no hay que ejecutarlo por consola).

Debemos tener en cuenta lo siguiente:

* Es sensible a minúsculas y mayúsculas, no es lo mismo buscar functionalRole que functionalrole.
* El carácter * es reservado, no puede buscarse ese carácter.
* La búsqueda solo funciona para ficheros que contengan texto.
* Podemos buscar por un texto o por fichero, pero son excluyente, si buscamos por fichero no se busca lo que hayamos puesto en el campo de búsqueda y viceversa.

Cuando lo ejecutamos, clicando sobre él, aparece lo siguiente:

![](https://user-images.githubusercontent.com/22986182/116868168-94267500-ac0e-11eb-9bf3-db8ecc236396.png)

El funcionamiento es muy simple:

Primeramente seleccionamos el fichero origen sobre el que realizar la búsqueda.

![](https://user-images.githubusercontent.com/22986182/116868214-adc7bc80-ac0e-11eb-9d2d-0114b52a8fca.png)

A continuación, podemos elegir entre 2 opciones , introducir un texto a buscar (por ejemplo un id) o bien seleccionar un fichero que contenga varios datos (por ejemplo varios ids):

![](https://user-images.githubusercontent.com/22986182/116868229-b15b4380-ac0e-11eb-8b5a-c23d7f702119.png)

Si seleccionamos la opción de buscar por fichero, donde estarán los valores a buscar, debemos tener en cuenta que:

* Cada registro que queramos buscar debe ir en una línea diferente.
* El éxito de la búsqueda depende del valor que pongamos en el campo de la búsqueda (esto también aplica si solo buscamos en el campo de texto)
* Un ejemplo:

![](https://user-images.githubusercontent.com/22986182/116868605-5a09a300-ac0f-11eb-8d00-3706489efd3c.png)

El botón buscar se activará una vez tengamos seleccionado el fichero origen y los datos a buscar.

Al pulsar sobre el botón, comenzará el proceso, el cual nos avisará que finaliza mostrando "PROCESO FINALIZADO" en el cuadro de texto:

![](https://user-images.githubusercontent.com/22986182/116868305-d94aa700-ac0e-11eb-8cf8-19c4846b5be6.png)

El tiempo de procesado puede variar según el número de líneas del fichero origen y del fichero que contiene los datos a buscar.

El resultado de la búsqueda se guarda en un fichero que se llamará igual que el fichero origen pero con el sufijo _BUSC: SSTLAV02.20210112043032_BUSC.dat

**TIPS**

Existe de la posibilidad de extraer más líneas además de la encontrada, me explico... Hay ocasiones (por ejemplo al buscar en un log) que aunque el id esté en la primera línea, la información que nos interesa está alguna línea más abajo, por ejemplo:

![](https://user-images.githubusercontent.com/22986182/116868363-f0899480-ac0e-11eb-87a6-e1e30adec06b.png)

En este caso tenemos un identificador en la primera línea pero la información del error está 3 líneas más abajo.

Cuando tengamos un caso así, podemos indicarle al buscador el número de líneas que queremos obtener para ese identificador, para ello debemos añadir lo siguiente al campo o fichero de búsqueda:

![](https://user-images.githubusercontent.com/22986182/116868307-dbad0100-ac0e-11eb-93b7-904447db99e1.png)

Cuando ponemos * seguido de un número indicamos el número de líneas adicionales que queremos obtener del fichero. Si ponemos *1 sacará la línea donde se haya encontrado la ocurrencia y además una línea más adicional.

Si no se indica nada entonces únicamente saca la línea de la ocurrencia.


