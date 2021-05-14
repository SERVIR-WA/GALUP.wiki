# Software Installation and Setup

## System Requirements

- Operating system: 32-bit or 64-bit version of _[Windows](https://www.microsoft.com/en-us/windows/)_
- Windows Edition: Windows 7 or Windows 10
- Recommended [RAM](https://en.wikipedia.org/w/index.php?title=Random-access_memory&oldid=1022460601) size: **8 GB**

> :pushpin:<br>
> To successfully load the Processing Algorithms that the GALUP team
> developed, the QGIS **3.10.8** version is particularly **REQUIRED**. To avoid
> any potential conflicts, please first <ins>perform an uninstallation</ins>
> before moving forward on this instruction, if another version of QGIS is
> installed on your computer.

## Installation Steps

1. [Install QGIS 3.10.8](https://github.com/SERVIR-WA/GALUP/wiki/Installation#step-1---tools-download)
2. [Install PyLUSAT](https://github.com/SERVIR-WA/GALUP/wiki/Installation#step-2---tools-installation)
3. [Load Processing Algorithms in QGIS](https://github.com/SERVIR-WA/GALUP/wiki/Installation#step-3---load-the-tools)

### 1. Install QGIS 3.10.8

1. Go to [https://qgis.org/en/site/](https://qgis.org/en/site/).
2. Click  **[Download Now](https://qgis.org/en/site/forusers/download.html)**.
3. Go to **ALL RELEASES** where you can download **_Previous releases of QGIS_**
   **_are still available [here](https://qgis.org/downloads/)_**.
4. Download `QGIS-OSGeo4W-3.10.8-1-Setup-x86_64.exe`, if you are using 64-bit
   system, or download `QGIS-OSGeo4W-3.10.8-1-Setup-x86.exe`, if you are using
   32-bit system.
5. Double-click the downloaded installation file and follow the installation
   instruction to install **QGIS 3.10.8** on your computer.

### 2. Install [PyLUSAT](https://pypi.org/project/pylusat/): Python for Land-Use Suitability Analysis Tools

1. Go to [https://github.com/SERVIR-WA/GALUP](https://github.com/SERVIR-WA/GALUP).
2. Click **Code**, and then click **Download ZIP** to download the _lucis\_qgis_
   repository (see image below).<br>
   ![github home](images/download_repo.gif)
3. **Unzip** the downloaded `GALUP-master.zip`.
4. Open the unzipped folder, go to _install_, copy and paste _QGIS 3.10.8_
   (the entire folder) to **QGIS 3.10** root folder, i.e., the installation
   folder (`C:\Program Files (x86)\QGIS 3.10`, if on a 32-bit system).
5. Open _QGIS 3.10.8_ you just copied and double-click to **run** the
   `install_pylusat.bat` file.
6. A pop-up window will ask you two questions:
   <ol type="a">
      <li><b>Specify the root folder of QGIS:</b> type or paste the path,
      e.g., <code>C:\Program Files (x86)\QGIS 3.10</code>.</li>
      <li><b>Is the QGIS a long term release [Y/N]</b>: type <i><b>Y</b></i>
      (case insensitive).</li>
   </ol>
7. Press **Enter** key and wait for the installation to complete.<br>
   ![batch_window](images/batch_window.gif)

### 3. Load Processing Algorithms in QGIS

1. Open the **QGIS Desktop 3.10.8** program from **Start Menu**.
2. Check out this [Processing link](https://docs.qgis.org/3.10/en/docs/user_manual/processing/intro.html)
   make sure _Processing_, a [Core Plugin](https://docs.qgis.org/3.10/en/docs/user_manual/plugins/core_plugins/index.html#core-plugins) of QGIS, is **activated**.
   > :bulb:<br>
   > QGIS has been designed with a plugin architecture. This allows many new
   > features and functions to be easily added to the application. Some of the
   > features in QGIS are actually implemented as [plugins](https://docs.qgis.org/3.10/en/docs/user_manual/plugins/plugins.html).
3. Open [Processing Toolbox](https://docs.qgis.org/3.10/en/docs/user_manual/processing/toolbox.html)
   on the **Menu bar** or Press `Ctrl+Alt+T`.
4. Click _Add Script to Toolbox_.
5. Locate the _algorithms_ folder within the _GALUP-master_ folder you
   downloaded from GitHub.
6. Select all the `*.py` files and click **Open**.
7. Now you can find all
   [Processing Algorithms](https://docs.qgis.org/3.10/en/docs/user_manual/processing/scripts.html?highlight=processing%20algorithm#input-and-output-types-for-processing-algorithms)
   developed by **GALUP** under the
   [Scripts](https://docs.qgis.org/3.10/en/docs/user_manual/processing/console.html?highlight=scripts#creating-scripts-and-running-them-from-the-toolbox)
   dropdown menu.<br>
![load_tools](images/qgis_load_tools.gif)
