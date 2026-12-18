[To main Workshop wiki](https://github.com/uic-ric/workshop-data/wiki)

# General Information

## Workshop days
1. [R Essentials for Data Analysis](#r-essentials-for-data-analysis)
2. [Linux and High-Performance Computing](#linux-and-high-performance-computing)
3. [Bioinformatics in Python](#bioinformatics-in-python)
4. [RNA-seq analysis](#rna-seq-analysis) (prerequisite: R and Linux/HPC)
5. [NGS Applications in Genomics](#ngs-applications-in-genomics) (prerequisite: Linux/HPC)

## Prerequisites

"_R and Linux/HPC_" are prerequisites for the "_RNA-seq and NGS sections_". Participants who are already comfortable with these topics may choose to skip those sessions.

"_**Self-evaluation quizzes**_" are available to help determine whether you need the introductory sessions:
* **R self-assessment**: [https://go.uic.edu/ric_r_quiz](https://go.uic.edu/ric_r_quiz)
* **Linux self-assessment**: [https://go.uic.edu/ric_linux_quiz](https://go.uic.edu/ric_linux_quiz)

**_If an attendee opts out of prerequisite workshop day(s), they assume full responsibility for the level of skill required for the later workshop days. No refunds, discounts, or supplementary lessons will be given._**

## Venue(s)

* **IN PERSON**. Molecular Biology Research Building (MBRB), Rm 1152. NOTE: Light refreshments and lunch will be provided to in-person participants
* **ONLINE**.  NOTE: Details, i.e. URL and access codes, for the online workshop will be provided approximately 1 week before each workshop day.

**Time:** Sessions begin promptly at 9 am and end at 4:45 pm. 

**Zoom Registration:** _**For ONLINE participants only**_. You will have to register for each workshop separately. Zoom registration details will be sent to all the attendees prior to the workshop.   Also, be sure to read our [Tips for Online workshops](https://github.com/uic-ric/workshop-data/wiki/Tips-for-Online-workshops).

If you have any questions please contact us at cribioinfo@uic.edu.

# Desktop/Laptop Requirements

Laptop/desktop computer with at least 4GB RAM. Windows, Mac, or Linux, and high-speed Internet connection.

## External display (_OPTIONAL_ and _ONLINE Users ONLY_) 

If you have access to an external display, we recommend that you setup your laptop with an external display and extend your desktop so that you can have separate screens for the online workshop and your work, i.e. RStudio or SSH client. Please note. If you do NOT have an external display, you will still be able to fully participate in the workshop. Having an external display is NOT a requirement for the workshop.  The following URLs have instructions for setting up a dual display for different operating systems.

* Window 10: https://support.microsoft.com/en-us/help/4340331/windows-10-set-up-dual-monitors
* Windows 7: https://support.microsoft.com/en-us/help/976064/guided-help-dual-monitor-setup-is-easy-in-windows-7
* macOS: https://support.apple.com/guide/mac-help/use-multiple-displays-mchl7c7ebe08/m​ac

# Things to install prior to the workshop

Please complete the following items before the workshop days you will be attending.

## R Essentials for Data Analysis

### Install R on your laptop

The following are links to installation instructions for R.  We will be using v4 for the workshop. Please use the link that corresponds to the operating system on your laptop.

* Windows: https://cran.rstudio.com/bin/windows/base/    
* MacOS: https://cran.rstudio.com/bin/macosx/
    * Note for **Mac users**: Check whether your computer has an Arm chip (install **arm64** R) or an Intel chip (install **x86_64** R). Mac Arm chips debuted in 2020, and all Mac computers sold since June 2023 are Arm.
    * To check on your computer: Click the Apple menu (top left) and choose _About This Mac_, and look at what it says for "Chip". Apple M1, M2, M3, M4, M5, or A18 Pro are all Arm chips. Intel chips may include Intel Core i5 or Intel Core i7.
* Linux: It is recommended to install via the package management system for your OS.  If you have any questions, send an email to cribioinfo@uic.edu.

If you have an older version of R installed on your laptop please update to v4.  Instructions on updating R can be found at https://uic-ric.github.io/workshop/updateR.html

### Install RStudio
Once you have R installed, please install RStudio.  The following link has installation instructions and links to the installers for different operating systems.

* Rstudio: https://www.rstudio.com/products/rstudio/download/#download

### Install Rtools

This is a set of tools that allows R to compile certain packages.  Please use the link that corresponds to the operating system on your laptop.

* Windows: https://cran.rstudio.com/bin/windows/Rtools/
* macOS (install Xcode and GNU Fortran compiler): https://mac.r-project.org/tools/

### XQuartz (Mac users only)

This installs the XQuartz terminal for Mac, which is a necessary external dependency for Cairo, which in turn is used by the ComplexHeatmap package to draw heatmaps.

https://www.xquartz.org

## Linux and High-Performance Computing

### Install SSH client

#### Windows

If you have a Windows computer, you will need to install SSH client prior to the workshop.
* We recommend PuTTY: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
* We recommend WinSCP: https://winscp.net/eng/index.php

#### Mac

If you have a MacOS computer, install an SFTP client.  
* We recommend CyberDuck: https://cyberduck.io/

### UIC VPN (_ONLINE Users ONLY_)

Remote users will need to use the UIC VPN to access the HPC system (Lakeshore).  For instructions on how to setup and use the UIC VPN please visit https://help.uillinois.edu/TDClient/37/uic/KB/ArticleDet?ID=974

### Setup 2 factor authentication

Make sure to enable Duo 2 factor authentication (2FA) for your account (https://verify.uillinois.edu).  
Also, make sure to have your chosen 2FA device with you on the workshop days. 


## Bioinformatics in Python

### UIC VPN (_ONLINE Users ONLY_)

Remote users will need to use the UIC VPN to access the OpenOnDemand system, where we will build and run Jupyter notebooks.  For instructions on how to setup and use the UIC VPN please visit https://help.uillinois.edu/TDClient/37/uic/KB/ArticleDet?ID=974

### Setup 2 factor authentication

Make sure to enable Duo 2 factor authentication (2FA) for your account (https://verify.uillinois.edu).  
Also, make sure to have your chosen 2FA device with you on the workshop days. 

## RNA-seq analysis

Setup a SSH client and UIC Duo 2 factor authentication.  _ONLINE users_ will also need to setup the UIC VPN.  Instructions can be found under  [Introduction to Linux/HPC](https://github.com/uic-ric/workshop-data/wiki/Summer#introduction-to-linuxhpc)

Install R, Rstudio, and Rtools.  Instructions can be found under  [Introduction to R](https://github.com/uic-ric/workshop-data/wiki/Summer#introduction-to-r)

In addition to the above requirements, install the R packages `edgeR`, `ComplexHeatmap`, `rtracklayer`, `ggplot2`, and `ggrepel`  prior to the workshop day.  

To install these packages, open an RStudio session and in the Console window, in the bottom left of RStudio, type the following commands.  If the installation process asks you to ``Update all/some/none [a/s/n]:`` respond with ``n``.

1. Install Bioconductor. If you have not already done so, install BiocManager for Bioconductor tools

```R
if ( ! requireNamespace("BiocManager", quietly = TRUE) ) 
  install.packages("BiocManager")
```

2. Bioconductor packages. Install edgeR, ComplexHeatmap, and rtracklayer from Bioconductor.

```R
BiocManager::install(c("edgeR", "ComplexHeatmap", "rtracklayer"), update=F)
```
3. CRAN packages. Install ggplot2 and ggrepel.

```R
install.packages(c("ggplot2", "ggrepel"))
```

4. Check installations. Try to load each package to confirm that the installation was successful:

```R 
library(edgeR)
library(ComplexHeatmap)
library(rtracklayer)
library(ggplot2)
library(ggrepel)
```

## NGS Applications in Genomics 

Setup a SSH client and UIC Duo 2 factor authentication.  _ONLINE users_ will also need to setup the UIC VPN.  Instructions can be found under  [Introduction to Linux/HPC](https://github.com/uic-ric/workshop-data/wiki/Summer#introduction-to-linuxhpc)

Also install the Integrative Genomics Viewer (IGV) prior to the workshop day.  The following link has information for installing on macOS, Windows and Linux platforms.  Choose the option for your operating system and follow the instructions given on this site.

https://igv.org/doc/desktop/#DownloadPage/

**NOTE FOR MAC USERS**.  The "default" installation button for IGV will appear as the Apple chip, a.k.a Apple Silicon.  Make sure to install the proper version for your computer.  If you computer has an Intel chip be sure to install the Mac Intel version.

<div style="text-align:center">
<img src="https://github.com/uic-ric/uic-ric.github.io/blob/main/wiki_images/IGV_mac_1.png" height="400px" align="center">
</div>

If you are not sure if your computer has a Intel or Apple Silicon processor click on the Apple menu and select _About this Mac_.  

<img src="https://github.com/uic-ric/uic-ric.github.io/blob/main/wiki_images/IGV_mac_2.png">

<img src="https://github.com/uic-ric/uic-ric.github.io/blob/main/wiki_images/IGV_mac_3.png" height="300px">

In the dialog, if the processor name contains the word "Intel" then it's an Intel chip.  If the processor name starts with Apple and has an M number, then it is Apple Silicon.
