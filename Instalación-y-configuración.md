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

## Configuración del plugçin

Para configurar el plug-in, una vez abierto un proyecto ves a **Configuración del proyecto** y selecciona **Memoria de traducción y traducción automática**, ya sea para **Todas las combinaciones de idioams** como para una combinación de lenguas determinada. Después selecciona **Utilizar** y haz clic en **MTUOC-MACHINE TRANSLATION** y aparecerá este plug-in:

<img src="https://github.com/aoliverg/imageswiki/blob/main/use-MTUOC-Trados-Plugin.PNG" width=1000>

Si está seleccionado, deseleccionalo y haz clic en **Configuración**. Aparecerá la siguiente pestaña:

### Pestaña General

<img src="https://github.com/aoliverg/imageswiki/blob/main/general-MTUOC-Trados-Plugin-eng.PNG" width=400>

En esta pestaña podemos configurar la **IP** (o nombre del servidor) y el **Puerto** of the MTUOC server. No language pair is provided as each IP and port serves an unique language pair. The plug-in, nor Trados, make no language verification, so the user should know the language pair of the IP and port combination.

### Connection test tab

<img src="https://github.com/aoliverg/imageswiki/blob/main/prueba%20de%20conexi%C3%B3n-MTUOC-Trados-Plugin-eng.PNG" width=400>

In this tab we can perform a connection test to make sure the server works properly. Write or paste a source sentence and clic on the button **Send**

### Advanced tab

<img src="https://github.com/aoliverg/imageswiki/blob/main/avanzado-MTUOC-Trados-Plugin-eng.PNG" width=400>

In this tab some advanced configuration can be set:

* **Cache - Keep the cache (days)**: to set how many days the cache sould be set. You can also delete the cache at any moment clicking on the **Delete cache** button.
* **Translation configuration**:
* **Score**: the score given to the machine translation. This allows to combine machine translation with translation memories. The machine translation target will be selected of the best translation memory match is under this score.
* **Description**: the description string that will be set in the SDLXLIFF file of the project. The following values can be set: Unknown, TM, Machine translation, Alignment, Context TM, Adaptative Machine Translation, Nmt and AutomaticTranslation.


To accept the configuration the button **Accept** can be clicked in any tab.

To close and accept the project settings click on the button **OK**.

Once the configuration is done, the source segments will be translated with the MTUOC server set in the configuration.
