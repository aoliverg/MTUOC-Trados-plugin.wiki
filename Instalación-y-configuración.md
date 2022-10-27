## Descarga del plug-in

Descarga el plug-in para tu versión de Trados Studio. En este momento se ofrecen plug-ins para cada una de las siguientes versiones: 2019, 2021 and 2022. Una vez descargada, descomprime el archivo.

## Instalación del plug-in

Desinstala cualquier versión anterior de MTUOC Trados plug-in antes de instalar una nueva versión. Abre la carpeta descomprimida y haz doble clic sobre el archivo:

![](https://github.com/aoliverg/imageswiki/blob/main/arxiu-MTUOC-Trados-Plugin.PNG)

Aparecerá la siguiente pantalla:


<img src="https://github.com/aoliverg/imageswiki/blob/main/installador-MTUOC-Trados-Plugin-spa.PNG" width=400>


Elige la versión correcta de Trados Studio y la carpeta /Choose the correct version of Trados Studio and the folder (para todos los ordenadores del dominio, para el usuario actual o para todos los usuarios) donde se instalará el plug-in. Haz cli en el botón **Next**. Una vez se ha completado la instalación haz clic en el botón **Finnish**.

## Aviso de complemento sin firmar

Dependiendo de la versión del plug-in, al abrir Trados Studio, puede aparecer un aviso indicando que el plug-in no está firmado. Un aviso como el siguiente:

<img src="https://github.com/aoliverg/imageswiki/blob/main/sinfirmar-MTUOC-Trados-Plugin-spa.PNG" width=400>

Responde **Sí**.

Trados firma los plug-ins bajo petición del desarrollador. Dado que este proceso puede tardar algunos días, puedes encontrarte con algún plug-in sin firmar durante algún tiempo.

## Configuración del plug-in

Para configurar el plug-in, una vez abierto un proyecto ves a **Configuración del proyecto** y selecciona **Memoria de traducción y traducción automática**, ya sea para **Todas las combinaciones de idioams** como para una combinación de lenguas determinada. Después selecciona **Utilizar** y haz clic en **MTUOC-MACHINE TRANSLATION** y aparecerá este plug-in:

<img src="https://github.com/aoliverg/imageswiki/blob/main/use-MTUOC-Trados-Plugin.PNG" width=1000>

Si está seleccionado, deseleccionalo y haz clic en **Configuración**. Aparecerá la siguiente pestaña:

### Pestaña General

<img src="https://github.com/aoliverg/imageswiki/blob/main/general-MTUOC-Trados-Plugin-eng.PNG" width=400>

En esta pestaña podemos configurar la **IP** (o nombre del servidor) y el **Puerto** of the MTUOC server. No language pair is provided as each IP and port serves an unique language pair. The plug-in, nor Trados, make no language verification, so the user should know the language pair of the IP and port combination.

### Pestaña prueba de conexión

<img src="https://github.com/aoliverg/imageswiki/blob/main/prueba%20de%20conexi%C3%B3n-MTUOC-Trados-Plugin-spa.PNG" width=400>

En esta pestaña podemos llevar a cabo una prueba de traducción para asegurarnos de que el servidor de traducción funciona correctamente. Escribe o engancha una oración en la lengua de partida y haz clic en el botón **Enviar**.

### Pestaña avanzado

<img src="https://github.com/aoliverg/imageswiki/blob/main/avanzado-MTUOC-Trados-Plugin-eng.PNG" width=400>

En esta pestaña podemos hacer una serie de configuraciones avanzadas:

* **Caché - Conserva la caché (días)**: para establecer el número de días que se tiene que mantener la caché. Puedes borrar la caché en cualquier momento haciendo clic en el botón **Elimina caché**.
* **Configuración de la traducción**:
* **Puntuación**: la puntuación dada a la traducción automática. Esto permite combinar traducción automática y memorias de traducción. El segmento traducido automáticamente se seleccionará si la mejor coincidencia de la memoria de traduccion está por debajo de esta puntuación.
* **Descripción**: la cadena de descripción que se guardará el archivo SDLXLIFF para los segmentos traducidos provinientes de traducción automática. Se puede establecer uno de los siguientes valores: Unknown, TM, Machine translation, Alignment, Context TM, Adaptative Machine Translation, Nmt and AutomaticTranslation.

Para aceptar la configuración, haz clic en el botón **Aceptar**.

Para cerrar la pantalla de configuración del plugçin y aceptar la configuración del proyecto haz clic en el botón **Aceptar**.
To close and accept the project settings click on the button **OK**.

Una vez llevada a cabo la configuración del plug-in, los segmentos en la lengua de partida se traducirán automáticament cono el servidor de traducción MTUO indicado.
