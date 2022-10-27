## Downloading the plug-in

Download the plug-in for your version of Trados Studio. At the moment we offer a plug-in for each of the following versions: 2019, 2021 and 2022. Once downloaded, unzip the file.

## Installing the plug-in

Uninstall any previous versions of the MTUOC Trados plugin before installing the new version. Open the uncompressed folder and doble-clic to the file:

![](https://github.com/aoliverg/imageswiki/blob/main/arxiu-MTUOC-Trados-Plugin.PNG)

The following interface will appear:


<img src="https://github.com/aoliverg/imageswiki/blob/main/installador-MTUOC-Trados-Plugin-eng.PNG" width=400>


Choose the correct version of Trados Studio and the folder (for all the domain computers, current user or all users) where the plug-in will be installed. Clic on the **Next** button. Once the installation is completed click on the **Finnish** button.

## Unsigned plug-in warning

Depending on the version of the plug-in, when opening Trados Studio, a warning indicating that the plug-in is unsigned may appear. As the following one:



<img src="https://github.com/aoliverg/imageswiki/blob/main/sinfirmar-MTUOC-Trados-Plugin-eng.PNG" width=400>

Answer **Yes**.

The plug-ins are signed by Trados and we ask for the signature once a new version of the plug-in is released. As this process takes some days, you may eventually find unsigned plug-ins.

## Plug-in configuration

To configure the plug-in, once opened a project go to **Project Configuration** and select **Translation memory and machine translation**, either for **All language combination** or for a given languae combination. Then select **Use** and clic on **MTUOC-MACHINE TRANSLATION** and this plug-in will appear:

<img src="https://github.com/aoliverg/imageswiki/blob/main/use-MTUOC-Trados-Plugin.PNG" width=1000>

Unselect it, in case it's selected, and then clic on **Settings**. The following interface will appear:

### General tab

<img src="https://github.com/aoliverg/imageswiki/blob/main/general-MTUOC-Trados-Plugin-eng.PNG" width=400>

In this tab we can set the **IP** (or server name) and **Port** of the MTUOC server. No language pair is provided as each IP and port serves an unique language pair. The plug-in, nor Trados, make no language verification, so the user should know the language pair of the IP and port combination.

### Connection test tab

<img src="https://github.com/aoliverg/imageswiki/blob/main/prueba%20de%20conexi%C3%B3n-MTUOC-Trados-Plugin-eng.PNG" width=400>

In this tab we can perform a connection test to make sure the server works properly. Write or paste a source sentence and clic on the button **Send**

### Advanced tab

<img src="https://github.com/aoliverg/imageswiki/blob/main/avanzado-MTUOC-Trados-Plugin-eng.PNG" width=400>

In this tab some advanced configuration can be set:

* **Cache - Keep the cache (days)**: to set how many days the cache sould be kept. You can also delete the cache at any moment clicking on the **Delete cache** button.
* **Translation configuration**:
* **Score**: the score given to the machine translation. This allows to combine machine translation with translation memories. The machine translation target will be selected of the best translation memory match is under this score.
* **Description**: the description string that will be set in the SDLXLIFF file of the project for the translated segments coming from machine translation. The following values can be set: Unknown, TM, Machine translation, Alignment, Context TM, Adaptative Machine Translation, Nmt and AutomaticTranslation.


To accept the configuration the button **Accept** can be clicked in any tab.

To close and accept the project settings click on the button **OK**.

Once the configuration is done, the source segments will be translated with the MTUOC server set in the configuration.
