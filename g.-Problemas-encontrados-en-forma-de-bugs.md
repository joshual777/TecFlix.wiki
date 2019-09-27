**Problema Lectura de archivo**

El archivo contenía un total de 5044 películas, las cuales almacenaban 27 datos cada uno, el archivo era en formato de csv, el problema estaba que a la hora de leer el archivo este era almacenado en una sola variables, por lo que accesar datos de esta forma era muy complicado

**Solucionado** Lo que se hace es comenzar a cortar el archivo cada vez que aparece una coma "," (principal característica del formato csv), esta son almacenadas en una lista de string, aun esta lista es muy larga, por lo que se procedió a crear una matriz esta iba a contener cada fila del archivo con sus respectivas características, con esto se puede acceder a estas por medio de un id asociada y a la característica de cada una por medio de un index.


**URL de imágenes**

El archivo csv contenía el url de la página de IMDB  de cada película, de esta se debía obtener el link, por lo que se procede a parsear la página y almacenar en una variables string todo este contenido, pero el archivo es igual o más grande que el archivo de metada, por lo que la lectura del link de la imagen y video no estaba fácil.

**Solucionado:** Se procede a partir dicho String y almacenarlo en una lista, para hacer esto se decide cortar este texto cada vez que aparezca la palabra "https:", ya que tanto el link de a imagen como el del video iban a comenzar por esto. Una vez que se obtiene esto se visualiza el html de la página web para dar una idea de donde esta el dato del link, teniendo una idea, de la lista formada con el html se ingresa un index ( para cada una) y de esta forma se logra se obtienen dichos URL.


**Paginación**

Como requerimientos del proyecto esta en que por cada página mostrada en la interfaz gráfica, tanto la página anterior como la siguiente deben estar almacenadas en memoria, esto implica llamar del archivo la lista con la información respectiva.

**No solucionado del todo:** Solo el hecho de llamar de el Url de la película del archivo ya demandaba tiempo, pero llamar todo los datos de una sola película causaba que el programa se hiciera mas lento conforme mas avanzaban las película, lo cual eliminaba completamente la eficiencia del proyecto y la experiencia de usuario, por lo que para no eliminar esta función se procede solo llamar el título de la película y mostrarlo en consola, para dar una idea del nivel de página en el que se está actualmente.

**Ventana de Información**

Otro de los requerimientos del sistema implicaba que el usuario pudiese oprimir una de las nueve películas mostradas en la interfaz y esta desplegaba la información pertinente a la misma. 

**No solucionado del todo:** La información de la película se muestra, pero no se logra mostrar el video ni la imagen (pese a que esta si se muestra en la ventana principal). Para no eliminar esto, se procede a crear un botón que redireccione al usuario a la página de IMDB respectiva de cada película.

**Scroll**

Como experiencia de usuario, un requerimiento era que el usuario pudiese hacer scroll en la pantalla, de esta forma pudiera navegar por las diferentes páginas.

**No solucionado del todo:** Si bien es cierto esta función iba a ser compartida con la de paginado y así fue contemplado, el evento scroll existe y funciona, pero este iba a ser enlazado con contadores para las páginas, dicho mecanismo no sirvió aparte de que el programa ya con paginación es lento se omite esto, ya que lo podía hacer aun mas lento.


**Zoom**

Un último requerimiento del programa era poder hacer zoom, esto era que la cantidad de películas mostradas en pantalla variaran según el tamaño de la pantalla.

**No solucionado:** Si bien es cierto se contemplaron las variables que tomaban la medición del ancho y largo de la ventana, esto iba a implicar un ajuste automático de todas las funciones vitales del programa, la cuales eran paginación, despliegue y conteos, además se le añade que esto fue considerado como última instancia al desarrollo del proyecto, por lo que no alcanzó el tiempo para implementarlo.











