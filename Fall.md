[To main Workshop wiki](https://github.com/uic-ric/workshop-data/wiki)

# General Information

## Workshop days

1.  **[R Essentials for Data Analysis](#R-Essentials-for-Data-Analysis)**:<br>
Learn the RStudio interface and programming language, including data types, basic programming, reading and writing data, installing packages, and basic statistics. The workshop also covers data manipulation and programming, plotting with ggplot2, and additional statistical tests, including summary statistics, parametric and non-parametric tests, and multiple regression.
2.  **[Advanced Statistics in edgeR](#Advanced-Statistics-in-edgeR)**:<br>
Learn how to run pairwise, multi-group,and multi-factor statistics (e.g. one-way or two-way ANOVA, repeated measures), and batch effect corrections, in edgeR. Practice visualizing results in PCA plots and heatmaps. Applicable to RNA-seq, ChIP-seq, ATAC-seq, bisulfite-seq, and metagenomics. 
3.  **[Pathway Enrichment](#Pathway-Enrichment)**:<br>
Review and discussion of databases, statistical methods, and tools available for pathway analysis, including Gene
Ontology, KEGG, MSigDB/GSEA, and [Ingenuity Pathway Analysis (IPA)](#Complimentary-IPA-Analysis---Workshop). Network analysis and visualizations discussed as well.
4.  **[Single Cell RNA-seq](#Single-Cell-RNA-seq)**:<br>
Single cell transcriptome quantification, quality control, normalization, and clustering. Statistical tests for differential
expression and composition. Evaluating the robustness of results, and putative cell type identification. Integration of scRNA-seq with VDJ or feature profiling data, as well as trajectory analysis, will also be covered.
5.  **[Machine Learning](#Machine-Learning)**:<br>
Strategies for feature selection from -omics and clinical data sets, review of classification algorithms (e.g., Random Forest, Neural Net), machine learning model training, model evaluation (ROC/AUC, precision-recall, confusion matrix), and model interpretation for machine learning applications in -omics data sets.
6. **[Metagenomics](#Metagenomics)**:<br>
Overview of amplicon and shotgun approaches and a discussion of the pros and cons of each. Statistical analysis, such as alpha and beta diversity, and a comparison of taxonomic and functional quantitation.
7. **[AI Applications in Bioinformatics](#AI-Bioinformatics)**:<br> Overview of large language model fundamentals and agentic workflows, prompt engineering strategies, and practical applications in code development, documentation, hypothesis generation, and literature review, alongside a discussion of ethical considerations and emerging domain-specific models (e.g., protein and genomic foundation models) for -omics data.

**[Topics Review Day](#Topic-Review-Day)**:<br>  Each week, registered workshop participants in that week’s workshop will be invited to meet with the RIC on Friday for any additional questions on the material presented and to discuss applications of the topic in their own research. This will be a drop-in session (Virtual or In-person) without a formal teaching component to permit open-ended discussions. We will ask that participants sign up for specific time slots.


## Prerequisites

The Advanced Statistics in edgeR, Pathway Analysis, Single Cell RNA-seq, Machine Learning, and AI Applications in Bioinformatics days assume knowledge and skills that will be covered during the R workshop days (days 1). Registration for these prerequisite days is strongly recommended unless the attendee is very confident in their abilities. If an attendee opts out of prerequisite workshop days, then they assume full responsibility for the level of skill required for the later workshop days.

**_If an attendee opts out of prerequisite workshop day(s), they assume full responsibility for the level of skill required for the later workshop days. No refunds, discounts, or supplementary lessons will be given._**

## Venue(s)

* **IN PERSON**. Molecular Biology Research Building (MBRB) at [900 S. Ashland Ave.](https://goo.gl/maps/svXEiJJZEHhm5i396), Rm 1152/Rm 1009. _Note for non-UIC registrants:_ The closest public parking lot is the Paulina Street garage, 915 S Paulina. The Pink Line Polk stop is also nearby.

* **ONLINE**.  Details, i.e. URL and access codes, for the online workshop, will be provided approximately 1 week before each workshop day.

**Time:** Sessions begin promptly at 1 p.m. and end at 4:45 p.m. 

**Zoom Registration:** _**For ONLINE participants only**_. You will have to register for each workshop separately. Zoom registration details will be sent to all the attendees prior to the workshop. Also, be sure to read our [Tips for Online workshops](https://github.com/uic-ric/workshop-data/wiki/Tips-for-Online-workshops).

If you have any questions please contact us at resinfocore@uic.edu.

# Desktop/Laptop Requirements

Laptop/desktop computer with at least 4GB RAM. Windows, Mac, or Linux, and high-speed Internet connection.  We recommend the following minimum versions for each operating system.

* Windows 10 or higher
* macOS 11 or higher is recommended.  _However_, 10.13 or higher is _REQUIRED_ for the workshops.
* Linux
   * Ubuntu 20 or higher
   * Redhat 7 or higher
   * Fedora 36 or higher
   * OpenSUSE 15 or higher

## External display (_OPTIONAL_ and _ONLINE Users ONLY_) 

If you have access to an external display, we recommend that you setup your laptop with an external display and extend your desktop so that you can have separate screens for the online workshop and your work, i.e. RStudio or SSH client. Please note. If you do NOT have an external display, you will still be able to fully participate in the workshop. Having an external display is NOT a requirement for the workshop.  The following URLs have instructions for setting up a dual display for different operating systems.

* Window 10: https://support.microsoft.com/en-us/help/4340331/windows-10-set-up-dual-monitors
* macOS: https://support.apple.com/guide/mac-help/use-multiple-displays-mchl7c7ebe08/m​ac

# Things to install prior to the workshop

Please complete the following items before the workshop days you will be attending.

## R Essentials for Data Analysis

### Install R on your laptop

The following are links to installation instructions for R. Please use the link that corresponds to the operating system on your laptop.

* Windows: https://cran.rstudio.com/bin/windows/base/    
* MacOS: https://cran.rstudio.com/bin/macosx/
  * Note for **Mac M1 users**: we still recommend installing the Intel build of R, which will run fine through Rosetta. You will likely have more success installing packages with this build.
  * **We recommend macOS 11 or higher**.  If you are running an older version of macOS and cannot upgrade please contact us (cribioinfo@uic.edu).
* Linux: It is recommended to install via the package management system for your OS.  If you have any questions, send an email to cribioinfo@uic.edu.
  * Debian/Ubuntu/Mint/derivatives: `sudo apt-get install r-base`
  * RedHat/CentOS/derivatives: `sudo yum install R`

If you have an older version of R installed on your laptop please update to at least v4.  Instructions on updating R can be found at https://uic-ric.github.io/workshop/updateR.html

### Install RStudio
Once you have R installed, please install RStudio.  The following link has installation instructions and links to the installers for different operating systems.

* Rstudio: https://www.rstudio.com/products/rstudio/download/#download

**For macOS users, we recommend macOS 11 or higher**.  If you are running an older version of macOS and cannot upgrade please contact us (cribioinfo@uic.edu).

### Install Rtools

This is a set of tools that allows R to compile certain packages.  Please use the link that corresponds to the operating system on your laptop.

* Windows: https://cran.rstudio.com/bin/windows/Rtools/
* macOS (install Xcode and GNU Fortran compiler): https://mac.r-project.org/tools/
* Linux: these tools were likely installed by your package manager when you installed R.

### XQuartz (Mac users only)

This installs the XQuartz terminal for Mac, which is a necessary external dependency for Cairo, which in turn is used by the ComplexHeatmap package to draw heatmaps.

https://www.xquartz.org

Note that we will install several other R packages during the workshop, but these do not need to be installed ahead of time.


## Advanced Statistics in edgeR

Install R, Rstudio, and Rtools.  Instructions can be found under [R Essentials for Data Analysis](#R-Essentials-for-Data-Analysis).

In addition to the above requirements, also install the R packages “edgeR”, “ComplexHeatmap”, "circlize", "biomaRt", and "ggplot2" prior to the workshop day. If you have already installed these packages, there is no need to install them again.

To install these packages, open an RStudio session, and in the Console window, in the bottom left of RStudio, type the following commands.  If the installation process asks you to ``Update all/some/none [a/s/n]:`` respond with ``n``.

1. CRAN packages 

```R
install.packages('ggplot2')
```

2. Install Bioconductor. If you have not already done so, install BiocManager for Bioconductor tools

```R
if ( ! requireNamespace("BiocManager", quietly = TRUE) ) 
  install.packages("BiocManager")
```

3. Bioconductor packages. Install edgeR, ComplexHeatmap, and biomaRt from Bioconductor.

```R
BiocManager::install("edgeR", update=F)
BiocManager::install("ComplexHeatmap", update=F)
BiocManager::install("circlize", update=F)
BiocManager::install("biomaRt", update=F)
```

4. Check installations. Try to load each package to confirm that the installation was successful:

```R 
library(edgeR)
library(ComplexHeatmap)
library(circlize)
library(biomaRt)
library(ggplot2)
```
## Pathway Enrichment

### Install R, RStudio, Rtools and important R packages

Install R, Rstudio, and Rtools.  Instructions can be found under [R Essentials for Data Analysis](#R-Essentials-for-Data-Analysis).

In addition to the above requirements, also install the following R packages: "ggplot2", "circlize", "tidyr", and "ComplexHeatmap". If you have already installed these packages, there is no need to install them again. 

1. If you have not already done so, install BiocManager for Bioconductor tools

```R
if ( ! requireNamespace("BiocManager", quietly = TRUE) ) 
  install.packages("BiocManager")
```

2. Install ggplot2, circlize, tidyr, and scales from CRAN.

```R
install.packages('ggplot2')
install.packages('circlize')
install.packages('tidyr')
install.packages('scales')
```

3. Install ComplexHeatmap from Bioconductor:

```R
BiocManager::install("ComplexHeatmap", update=F)
```

4. Try to load each package to confirm that the installation was successful:

```R
library(ggplot2)
library(circlize)
library(tidyr)
library(scales)
library(ComplexHeatmap)
```

### MSigDB registration

1. Open a web browser and navigate to https://www.gsea-msigdb.org/gsea/register.jsp
2. Fill out the registration form
   * Fill in your email address
   * Enter your organization, e.g. “University of Illinois at Chicago” or “University of Chicago”
3. Click **Register**

[[https://github.com/uic-ric/uic-ric.github.io/blob/main/wiki_images/MSigDB_Registration.png|width=500px]]

### GSEA application installation

1. Open a web browser and navigate to https://www.gsea-msigdb.org/gsea/downloads.jsp
2. Log in with your email
3. Download and install the appropriate build

[[https://github.com/uic-ric/uic-ric.github.io/blob/main/wiki_images/gsea_local_download.png|width=500px]]


## Complimentary IPA Analysis - Workshop
[Flyer](https://uofi.box.com/s/c1itft1m1zueerpns1qgnfta9ttulrwo)

The Research Informatics Core at UIC will host a FREE Introduction to Ingenuity Pathway Analysis (IPA) Workshop, presented by a Qiagen IPA representative, on Thursday, October 29, from 9:30 a.m. to 2:30 p.m. This workshop will provide a deeper look into the functionality of IPA and complement the pathway analysis workshop. Attendance is free; however, registration is required. Complimentary lunch will be provided for registered participants. **This workshop will be offered in person only**. To register, please visit [go.uic.edu/ipaworkshop] (http://go.uic.edu/ipaworkshop).


## Single Cell RNA-seq

Install R, Rstudio, and Rtools.  Instructions can be found under [R Essentials for Data Analysis](#R-Essentials-for-Data-Analysis).

There are a number of required packages that are _required_ for this workshop, and some others that are _optional_ (used in take-home exercises, but do not need to be installed to participate in the workshop day). If you have already installed these packages there is no need to re-install them.

**Required packages:** Seurat, multtest, circlize, ComplexHeatmap, dplyr, edgeR, ggplot2, Matrix

1. From bioConductor:

If you have not already done so, install BiocManager for Bioconductor tools

```R
if ( ! requireNamespace("BiocManager", quietly = TRUE) ) 
  install.packages("BiocManager")
```

```
BiocManager::install("multtest", update=F) 
BiocManager::install("ComplexHeatmap", update=F)
BiocManager::install("circlize", update=F)
BiocManager::install("edgeR", update=F)
```

2. From CRAN

```
install.packages('Seurat')
install.packages('Matrix')
install.packages('dplyr')
install.packages('tidyr')
install.packages('ggplot2')
```

3. Test loading:

```
library(Seurat)
library(multtest)
library(circlize)
library(ComplexHeatmap)
library(dplyr)
library(edgeR)
library(tidyr)
library(ggplot2)
library(Matrix)
```

**Highly recommended packages:** presto

`presto` has a very fast implementation of wilcox test, which we often use for differential expression statistics in single-cell. If it is installed, Seurat will use it and the differential stats will run much faster. If it is not installed then Seurat will use the base R function and differential stats will run slower.

Install devtools from CRAN:

```
install.packages('devtools')
```

Then install presto from GitHub:

```
devtools::install_github('immunogenomics/presto')
```

NOTE: if you see `Bad credentials` errors relating to a GitHub PAT credential, you can remove that by running `gitcreds::gitcreds_delete()` in R (confirming that you want to delete the credentials).

Test loading:

```
library(presto)
```


**Optional packages:** cowplot, CytoTRACE, fossil, monocle, tidyr, scds, SingleCellExperiment, vegan


1. Installation from BioConductor:

```
BiocManager::install("scds", update=F)
BiocManager::install("SingleCellExperiment", update=F) ## NOTE: this should get installed automatically when you install scds
BiocManager::install("monocle", update=F)
```

2. Installation from CRAN:

```R
install.packages('fossil')
install.packages('cowplot')
install.packages('vegan')
```

3. Install CytoTRACE, which is from a custom repository.

* Download the CytoTRACE installation source from https://cytotrace.stanford.edu/. For the latest version go to the CytoTRACE website and then **click on Install R Package in the sidebar menu**.
* Execute the following commands in R. Modify the PATH/TO/DOWNLOAD to reflect the directory where you download the CytoTRACE installation package. Ensure that `devtools` is installed (needed for presto earlier).

```R
if ( ! requireNamespace("devtools"))
   install.packages("devtools")
devtools::install_local("PATH/TO/DOWNLOAD/CytoTRACE_0.3.3.tar.gz")
```

NOTE: If CytoTRACE could not be installed because `ERROR: dependency 'sva' is not available for package 'CytoTRACE'`, install “sva” using BiocManager.

```R
BiocManager::install("sva", update=F)
```

Note that when you load the CytoTRACE library there may be additional warnings that Python packages `scanoramaCT` and `numpy` are required for analyzing across multiple batches. For our purposes we do not need this functionality and these warnings can be ignored. Refer to the CytoTRACE documentation for more details (https://cytotrace.stanford.edu/).

4. Test loading:

```
library(cowplot)
library(CytoTRACE)
library(fossil)
library(monocle)
library(scds)
library(SingleCellExperiment)
library(vegan)
```

## Machine Learning

Install R, Rstudio, and Rtools.  Instructions can be found under [R Essentials for Data Analysis](#R-Essentials-for-Data-Analysis).

1. CRAN packages 

```R
install.packages("caret")
install.packages("ggplot2")
install.packages("glmnet")
install.packages("kernlab")
install.packages("MLmetrics")
install.packages("pROC")
install.packages("survival")
install.packages("survminer")
install.packages("tidyverse")
```

2. Install Bioconductor. If you have not already done so, install BiocManager for Bioconductor tools

```R
if ( ! requireNamespace("BiocManager", quietly = TRUE) ) 
  install.packages("BiocManager")
```

Installation from BioConductor:
```
BiocManager::install("TCGAretriever", update=F)
BiocManager::install("survcomp", update=F)
```

3. Check installations. Try to load each package to confirm that the installation was successful:

```R 
library(caret)
library(ggplot2)
library(glmnet)
library(kernlab)
library(MLmetrics)
library(pROC)
library(survcomp)
library(survival)
library(survminer)
library(TCGAretriever)
library(tidyverse)
```

## Metagenomics

Install R, Rstudio, and Rtools.  Instructions can be found under [R Essentials for Data Analysis](#R-Essentials-for-Data-Analysis)

In addition to the above requirements, also install the R packages `edgeR`, `ComplexHeatmap`, `biomformat` and `vegan` prior to the workshop day. 

To install these packages, open an RStudio session and in the Console window, in the bottom left of RStudio, type the following commands.  If the installation process asks you to ``Update all/some/none [a/s/n]:`` respond with ``n``.

1. If you have not already done so, install BiocManager for Bioconductor tools.

```R
if ( ! requireNamespace("BiocManager", quietly = TRUE) ) 
  install.packages("BiocManager")
```

2.  Install edgeR, ComplexHeatmap, and biomformat from Bioconductor

```R
BiocManager::install(c("edgeR", "ComplexHeatmap","biomformat"), update=F)
```

3. Install vegan from CRAN.

```R
install.packages("vegan")
```

4. Check installations. Try to load each package to confirm that the installation was successful:

```R 

library(ComplexHeatmap)
library(biomformat)
library(edgeR)
library(vegan)

```

### Take-home and Optional Exercises

There are a number of "Take-home" or optional exercises included in the _Introduction to Metagenomics_ workshop.  If you wish to run these exercises you will need to install the packages `dplyr`, `tidyr`, `KEGGREST`, `ANCOMBC`, `phyloseq`, and `microbiome`.


**NOTE**: Installing these packages is _**OPTIONAL**_ and not required for the _Introduction to Metagenomics_ workshop.

1. Install `dplyr` and `tidyr` from CRAN.

```R
install.packages("dplyr")
install.packages("tidyr")
```

2.  Install `KEGGREST`, `ANCOMBC`, `microbiome` and `phyloseq` from Bioconductor

```R
BiocManager::install(c("KEGGREST", "ANCOMBC", "microbiome", "phyloseq"), update=F)
```

3. Check installations. Try to load each package to confirm that the installation was successful:

```R 
library(dplyr)
library(tidyr)
library(KEGGREST)
library(ANCOMBC)
library(microbiome)
library(phyloseq)
```

## AI-Bioinformatics

We will utilize Large Language Models (LLM) to do exercises in this class. The choice of LLM to use is yours. Some of the exercises will generate R code that you could test on your own system. You will need to install R and additional libraries if you wish to test this code yourself.

Install R, Rstudio, and Rtools.  Instructions can be found under [R Essentials for Data Analysis](#R-Essentials-for-Data-Analysis)

In addition to the above requirements, also install the R packages `ggplot2`, and `tidyverse` prior to the workshop day. 

1. Install packages from CRAN

```R
install.packages("ggplot2")
install.packages("tidyverse")
```

2. Check installations. Try to load each package to confirm that the installation was successful:

```R 
library(ggplot2)
library(tidyverse)
```

