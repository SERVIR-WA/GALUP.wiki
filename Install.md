# Software Installation and Setup

## System Requirements

- _Operating system_: 32-bit or 64-bit version of [Windows&reg;](https://support.microsoft.com/en-us/windows/32-bit-and-64-bit-windows-frequently-asked-questions-c6ca9541-8dce-4d48-0415-94a3faa2e13d).
- _Recommended Windows edition_: Windows 7, Windows 10.
- _Recommended memory size_: **8 GB** of [RAM](https://en.wikipedia.org/w/index.php?title=Random-access_memory&oldid=1022460601).
- _System permission_: **Administrator Privilege** is needed to install QGIS.

> :pushpin: **QGIS 3.10.8 is a MUST**<br>
> To successfully load the _Processing Algorithms_ that the **GALUP** team
> developed, the QGIS **3.10.8** version is particularly **REQUIRED**. To avoid
> any potential conflicts, please first [perform an uninstallation](https://support.microsoft.com/en-us/windows/uninstall-or-remove-apps-and-programs-in-windows-10-4b55f974-2cc6-2d2b-d092-5905080eaf98)
> before moving forward on this instruction, if another version of QGIS is
> installed on your computer.

## Installation Steps

1. [Install QGIS 3.10.8](https://github.com/SERVIR-WA/GALUP/wiki/Install#1-install-qgis-3108)
2. [Install PyLUSAT](https://github.com/SERVIR-WA/GALUP/wiki/Install#-2-install-pylusatpython-for-land-use-suitability-analysis-tools)
3. [Load Processing Algorithms in QGIS](https://github.com/SERVIR-WA/GALUP/wiki/Install#3-load-the-processing-algorithms-lucis-open-tools-for-qgis)

### 1. Install QGIS 3.10.8

1. Go to [https://qgis.org/en/site/](https://qgis.org/en/site/).<br><br>
   > :bulb: **A tip for viewing external links**<br>
   > By default, clicking on a link in this page will open the link from the
   > _current tab_ in the _current window_ of the web browser,
   > to <ins>open a link in a **new tab**</ins>, press and hold <kbd>Ctrl</kbd> while
   > clicking; to <ins>open a link in a **new window**</ins>,
   > press and hold <kbd>Shift</kbd> while clicking.
2. Click  **[Download Now](https://qgis.org/en/site/forusers/download.html)**.
3. Go to **ALL RELEASES** where you can download **_Previous releases of QGIS_**
   **_are still available [here](https://qgis.org/downloads/)_**.
4. Download `QGIS-OSGeo4W-3.10.8-1-Setup-x86_64.exe`, if you are using 64-bit
   system, or download `QGIS-OSGeo4W-3.10.8-1-Setup-x86.exe`, if you are using
   32-bit system.
5. Double-click the downloaded installation file and follow the installation
   instruction to install **QGIS 3.10.8** on your computer.

<h3> 2. Install <a url="https://pypi.org/project/pylusat/">PyLUSAT</a>:
Python for Land-Use Suitability Analysis Tools</h3>

> :warning: **Is Internet connected?**<br>
> Internet connection is required throughout the installation process.

1. Go to [https://github.com/SERVIR-WA/GALUP](https://github.com/SERVIR-WA/GALUP).
2. Click **Code**, and then click **Download ZIP** to download the _GALUP_
   repository (see image below).<br>
   ![github home](images/download_repo.gif)
3. **Unzip** the downloaded `GALUP-master.zip`.
4. Open `GALUP-master -> install -> QGIS 3.10.8`.
5. Locate the folder that matches your operating system:
   <ol type="a">
      <li>for <b>32-bit</b>: Copy <code>pylusat 32-bit</code>
      (<ins>entire folder</ins>) and paste to
      <code>C:\Program Files (x86)\QGIS 3.10</code>.</li>
      <li>for <b>64-bit</b>: Copy <code>pylusat 64-bit</code>
      (<ins>entire folder</ins>) and paste to
      <code>C:\Program Files\QGIS 3.10</code>.</li>
   </ol>
6. Open the copied folder (not the old one) and **double-click**
   `install_pylusat.bat` to run it.
7. A pop-up window will ask you two questions (animation below is for 32-bit):
   <ol type="a">
      <li><b>Specify the root folder of QGIS</b>: Type or paste the same path
      as above, i.e., <code>C:\Program Files (x86)\QGIS 3.10</code> for 32-bit,
      or <code>C:\Program Files\QGIS 3.10</code> for 64-bit.</li>
      <li><b>Is the QGIS a long term release [Y/N]</b>: We indeed installed a
      "long term release" of QGIS, so type <b>Y</b> (case insensitive).</li>
   </ol>
8. Press **Enter** key and wait for the installation to complete.<br>
   ![batch_window](images/batch_window.gif)

### 3. Load the _Processing Algorithms_: LUCIS-OPEN Tools for QGIS

1. Open **QGIS Desktop 3.10.8** program from **Start Menu**.
2. Check out this _Processing_ [_link_](https://docs.qgis.org/3.10/en/docs/user_manual/processing/intro.html)
   to make sure **_Processing_**, a
   [Core Plugin](https://docs.qgis.org/3.10/en/docs/user_manual/plugins/core_plugins/index.html#core-plugins)
   of QGIS, is **activated**.<br> <br>
   > :bulb: **Plugins are at the core of QGIS**<br>
   > QGIS has been designed with a plugin architecture. This allows many new
   > features and functions to be easily added to the application. Some of the
   > features in QGIS are actually implemented as [plugins](https://docs.qgis.org/3.10/en/docs/user_manual/plugins/plugins.html).
3. Open [Processing Toolbox](https://docs.qgis.org/3.10/en/docs/user_manual/processing/toolbox.html)
   on the **Menu bar** or Press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>t</kbd>.
4. Click _Add Script to Toolbox_ (see the animation below).
5. Locate the _algorithms_ folder within the `GALUP-master` folder you
   downloaded from GitHub.
6. Select all the `*.py` files and click **Open**.
7. Now you can find all
   [Processing Algorithms](https://docs.qgis.org/3.10/en/docs/user_manual/processing/scripts.html)
   developed by **GALUP** under the
   [Scripts](https://docs.qgis.org/3.10/en/docs/user_manual/processing/console.html#creating-scripts-and-running-them-from-the-toolbox)
   dropdown menu.<br>
![load_tools](images/qgis_load_tools.gif)
