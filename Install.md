# Software Installation and Setup

## Installation Steps

1. [Install QGIS 3.10.8](https://github.com/chjch/lucis_qgis/wiki/Installation#step-1---tools-download)
2. [Install PyLUSAT](https://github.com/chjch/lucis_qgis/wiki/Installation#step-2---tools-installation)
3. [Load Processing Algorithms in QGIS](https://github.com/chjch/lucis_qgis/wiki/Installation#step-3---load-the-tools)

> Note: To successfully load the Processing Algorithms that the GALUP team
> developed, the QGIS **3.10.8** version is particularly **REQUIRED**. If you
> have other version of QGIS installed on your computer, please uninstall it
> first.

## 1. Install QGIS 3.10.8

1. Go to [https://qgis.org/en/site/](https://qgis.org/en/site/).
2. Click the **[Download Now](https://qgis.org/en/site/forusers/download.html)** button.
3. Go to **ALL RELEASES** where you can download _Previous releases of QGIS are still available_ [here](https://qgis.org/downloads/).
4. Download `QGIS-OSGeo4W-3.10.8-1-Setup-x86_64.exe`, if you are using 64-bit system, or download `QGIS-OSGeo4W-3.10.8-1-Setup-x86.exe`, if you are using 32-bit system.
5. Double-click the downloaded installation file and follow the installation instruction to install **QGIS 3.10.8** on your computer.

## 2. Install PyLUSAT: Python for Land-Use Suitability Analysis Tools

1. Go to [https://github.com/chjch/lucis_qgis](https://github.com/chjch/lucis_qgis).
2. Click **Code**, and then click **Download ZIP** to download the _lucis\_qgis_ repository (see image below).
![github home](images/test6.gif)
3. Unzip the downloaded `lucis_qgis-master.zip`.
4. Open the unzipped folder, go to _install_, copy and paste _QGIS 3.10.8_ (the entire folder) to **QGIS 3.10** root folder, i.e., the installation folder (`C:\Program Files (x86)\QGIS 3.10`, if on a 32-bit system).
5. Open _QGIS 3.10.8_ you just copied and double-click to **run** the `install_pylusat.bat` file.
6. A pop-up window will ask you two questions:
   - _Specify the root folder of QGIS:_ type or paste the path, e.g., `C:\Program Files (x86)\QGIS 3.10`.
   - _Is the QGIS a long term release [Y/N]:_ type _Y_ (case insensitive).
   ![batch_window](images/batch_window.gif)
7. Press **Enter** key and wait for the installation to complete.

## 3. Load Processing Algorithms in QGIS

1. Open the **QGIS 3.10.8** software from you start menu.
2. Click the python icon in the _Processing Toolbox Panel_ (if _Processing Toolbox Panel_ doesn't show up in your interface, go to the main menu bar, click _Processing_ and click the _Toolbox_) and click _add script to tool box_.
![toolbox panel](images/QGIS_Script_add1.png)  
3. Find the the `lucis_qgis-master` folder, and open the _algorithm_ folder.
4. Add all `.py` files into the QGIS.
![tools](images/QGIS_Scripts_add.png)
5. After adding the files, you can find all the tools in the _Scripts_ branch in the *Processing Toolbox* panel.
![addes_scripts](images/added_scripts.png)