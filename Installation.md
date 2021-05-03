# Software Installation

## Requirements

1. [QGIS 3.10.8](https://qgis.org/downloads/)
2. [PyLUSAT 0.4.0](https://pypi.org/project/pylusat/)

## Steps to Follow

>[Step 1 - Install QGIS](https://github.com/chjch/lucis_qgis/wiki/Installation#step-1---tools-download)<br>
>[Step 2 - Install PyLUSAT](https://github.com/chjch/lucis_qgis/wiki/Installation#step-2---tools-installation)<br>
>[Step 3 - Load the Tools](https://github.com/chjch/lucis_qgis/wiki/Installation#step-2---tools-installation)
---

## **Detailed Instruction**

### Step 1 - Install QGIS 3.10.8

1. Go to [https://qgis.org/en/site/](https://qgis.org/en/site/).
2. Click the **[Download Now](https://qgis.org/en/site/forusers/download.html)** button.
3. Go to **ALL RELEASES** where you can download _Previous releases of QGIS are still available_ [here](https://qgis.org/downloads/).
4. Download `QGIS-OSGeo4W-3.10.8-1-Setup-x86_64.exe`, if you are using 64-bit system, or download `QGIS-OSGeo4W-3.10.8-1-Setup-x86.exe`, if you are using 32-bit system.
5. Double-click the downloaded installation file and follow the installation instruction to install **QGIS 3.10.8** on your computer.


### Step 2 - Install PyLUSAT: Python for Land-Use Suitability Analysis Tools

1. Go to [https://github.com/chjch/lucis_qgis](https://github.com/chjch/lucis_qgis).
2. Click **Code**, and then click **Download ZIP** to download the _lucis\_qgis_ repository (see image below).
<image id="image-one" src="images/download_github2.png">
3. Unzip the downloaded `lucis_qgis-master.zip`.
4. Open the unzipped folder, go to _install_, copy and paste _QGIS 3.10.8_ (the entire folder) to **QGIS 3.10** root folder, i.e., the installation folder (`C:\Program Files (x86)\QGIS 3.10`, if on a 32-bit system).
5. Open _QGIS 3.10.8_ you just copied and double-click to **run** the `install_pylusat.bat` file.
6. A pop-up window will ask you two questions: 
   1. _Specify the root folder of QGIS:_ type or paste the path, e.g., `C:\Program Files (x86)\QGIS 3.10`. 
   2. _Is the QGIS a long term release [Y/N]:_ type _Y_ (for yes).
7. Press **Enter** key and wait for the installation to complete.

### Step 3 - Load the Tools

**1.** Unzip the *lucis_qgis* file (the file name is *lucis_qgis-master*) you just downloaded from last step.

**2.** Open the *install* folder and the copy the *QGIS 3.10.8* folder to the root folder of the *QGIS (3.10.8)* (e.g.,  C:\Program Files\QGIS 3.10, in most cases).

**3.** Open the QGIS 3.10 software from you start menu.

**4.** Click the python icon in the *Processing Toolbox Panel* (if *Processing Toolbox Panel* doesn't show up in your interface, go to the main menu bar, click *Processing* and click the *Toolbox*) and click *add script to tool box*.
<image id="image-two" src="images/QGIS_Script_add1.png">  

&nbsp;&nbsp;&nbsp;&nbsp;**4.1** Find the the *lucis_qgis* folder we download in the first step and open the *algorithm* folder.
  
&nbsp;&nbsp;&nbsp;&nbsp;**4.2** Add all files into the QGIS.
    <image id="image-three" src="images/QGIS_Scripts_add.png">

&nbsp;&nbsp;&nbsp;&nbsp;**4.3** After adding the *Scripts*, you can find all the tools in the *Scripts* branch in the *Processing Toolbox* panel.
    <image id="image-four" src="images/QGIS_Script_add4.png">











![image alt >](images/demo2_svg4.svg){: .align-left}

<img align="right" src="images/demo2_svg4.svg">

img[alt$=">"] {
  float: right;
}

<img src="images/demo2_svg4.svg" class="align-right" alt="">




 
<img src="images/QGIS_Script_add4.png" style="padding-left: 50px">  