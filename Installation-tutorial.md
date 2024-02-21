## For **WINDOWS**

1. Download and install **R** from [here](https://cran.r-project.org/bin/windows/base/).

2. Download and install **RStudio** from [here](https://www.rstudio.com/products/rstudio/download/#download).

3. Download and install the latest version of **Rtools** from [here](https://cran.r-project.org/bin/windows/Rtools/). **Rtools** is a toolchain bundle used for building R packages from source (those that need compilation of C/C++ or Fortran code).

4. Install the R package **devtools**. Open **RStudio** and type in the **R console**:
```r
install.packages("devtools")
```

5. Install the R package **SNPRelate** by typing in the **R console**:
```r
library(devtools)
install_github("zhengxwen/gdsfmt")
install_github("zhengxwen/SNPRelate")
```

6. Install **dartRverse**, see the specific section for this step below.

**We are done!!!**

## For **MACOS** 

1. Download and run the **R** installer from [here](https://cran.r-project.org/bin/macosx/).

2. Download and open the **RStudio app** from [here](https://www.rstudio.com/products/rstudio/download/#download). To install it you need to drag the application to the applications folder.

3. Install **Command-Line tools**. Open the **Terminal app** and type:
```
xcode-select --install
```

4. Install **Homebrew** by typing in the **Terminal app** the code below. **Homebrew** is a management system that simplifies the installation of software on macOS and Linux.
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

5. Add **Homebrew** to your PATH **if prompted**. After installing **Homebrew** you might see that in the last message "==> Next steps:" describes further instructions. Follow these instructions and type them in the **Terminal app**. These instructions should might be something similar to:
```
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/m1/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

6. Install **GNU Compiler Collection** (GCC) by typing in the **Terminal app**:
```
brew install gcc
```

7. Check the version of **GCC** you installed in the previous step by typing in the **Terminal app**:
```
gcc --version
```

8. Make a **symlink** (a symbolic link that points to another file or folder on your computer) from your GCC version to gcc using the **Terminal app**. Replace the `X` in the code below with the GCC version that you checked in the previous step.
```
ln -s gcc-X gcc
```

9. Install **GDAL** using Homebrew. **GDAL** is a translator library for raster and vector geospatial data. In the first command, we install the headers files first to avoid **GDAL** fail.
```
brew install gdal --HEAD
brew install gdal
```

10. Open **RStudio**. If you get warning messages such as **Setting LC_CTYPE failed, using "C"** or the error: **tar: Failed to set default locale**. Type the command below in the **R console** and then restart your **RStudio** session. Find more information [here](http://cran.r-project.org/bin/macosx/RMacOSX-FAQ.html#Internationalization-of-the-R_002eapp).
```r
system('defaults write org.R-project.R force.LANG en_US.UTF-8')
```

11. Create a makevars file and put the path to libgfortran into FLIBS. Open **RStudio** and type in the **R console**:
```r
dir.create('~/.R')
write.table("FLIBS=`gfortran -print-search-dirs | grep '^libraries:' | sed 's|libraries: =||' | sed 's|:| -L|g' | sed 's|^|-L|'`", file='~/.R/Makevars', col.names = FALSE, row.names = FALSE, quote = FALSE)
```

12. Install R package **devtools** by typing in the **R console** the command below.
```r
install.packages("devtools")
```

13. Install the R package **SNPRelate** from its GitHub repository by typing in the **R console** the commands below. If installation was successful you should see that the last message is `DONE (gdsfmt)` and `DONE (SNPRelate)`.
```r
library(devtools)
install_github("zhengxwen/gdsfmt")
install_github("zhengxwen/SNPRelate")
```

14. Install **dartRverse**, see the specific section for this step below.

## For **LINUX** (Ubuntu 20.04)

1. Install **R** by following [these instructions](https://docs.rstudio.com/resources/install-r/).

2. Install the **r-base-dev** package. Open **Terminal** and type the code below. This package compiles R packages from source (those that need compilation of C/C++ or Fortran code).
```
sudo apt-get install r-base-dev
```

3. Install the various packages that are required in LINUX by typing in **Terminal**:
```
sudo apt install libcurl4-openssl-dev libssl-dev libfontconfig1-dev libxml2-dev libharfbuzz-dev libfribidi-dev libfreetype6-dev libpng-dev libtiff5-dev libjpeg-dev gdal-bin proj-bin libgdal-dev libproj-dev libgmp3-dev jags
```

4. Download **RStudio** from [here](https://www.rstudio.com/products/rstudio/download/#download).

5. Install **RStudio** using the code below in **Terminal** specifying the location of the file that you downloaded in the previous step, for example: 
```
sudo gdebi '/home/vdiuser/Downloads/rstudio-2022.07.1-554-amd64.deb' 
```

6. Indicate where **RStudio** should search for the **R** executable. Locate the **R** executable first, then use the environment variable `RSTUDIO_WHICH_R` to specify the executable location and add it to the profile file (the shell script file that gets executed after login). Enter the following command in **Terminal** after updating the location of your specific R executable. Note that `~` is a shortcut to the current user's home directory. 
```
echo 'export RSTUDIO_WHICH_R=/opt/R/4.1.3/bin/R' >> ~/.profile
```

7. Source the **profile** file to update the change from the previous step. Type in **Terminal**:
```
source ~/.profile
```

8. Open **RStudio** by typing in **Terminal** (not from the desktop Applications menu):
```
rstudio
```

9. Install R package **devtools**. In the **R console** of **RStudio** type:
```r
install.packages("devtools")
```

10. Install the R package **SNPRelate** by typing in the **R console**:
```r
library(devtools)
install_github("zhengxwen/gdsfmt")
install_github("zhengxwen/SNPRelate")
```

11. Install **dartRverse**, see the specific section for this step below.

# dartRverse

## Rationale

We have developed a new suit of packages called **dartRverse** packages, that will replace the previous dartR package, which soon will be no longer supported. The new suit of packages are meant to be a 1:1 replacement and only in some instance very minor changes will be needed to update previous code. For example we reworked on the "output" of all functions, now being able to save figures in specified folders, which can be easier recovered and manipulated for further tweaking. The main reasons for splitting dartR into several packages and developing the **dartRverse** suit of packages was difficulty to maintain dartR, because of limits imposed by CRAN, but also limits due the the long time to test new function, when compiling the package. Therefore we were forced to split the package into several smaller packages. This has several advantages and in the best of all cases no disadvantages.

-   Easier maintenance.
-   Faster development.
-   Less dependencies on other packages.
-   Easier to become a contributor.
-   Have your own package developed that can be branded as part of the **dartRverse**.

The main paradigm was also that for our users nothing (or at as little as possible) needed to change and all existing code and scripts should still work. Also the installation process was meant to be straightforward and finally the coexistance between dartR and dartRverse packages should be possible (for the interim until dartR will be no longer supported).

## Installation

### install dartRverse

```{r, eval=FALSE}

#installs the necessary bioconductor packages
install.packages("devtools")
install.packages("BiocManager")
BiocManager::install("SNPRelate")

#install dartRverse (dartRverse) & core (dartR.base, dartR.data)
install.packages("dartRverse")

```

The **dartRverse** package is the first package to install and its only purpose is to support the installation of the other **dartRverse** packages. It will also be the first port of call to provide links to tutorials and other documentation.

If everything works well this should install two more packages with form the core version of **dartRverse**, namely dartR.base and dartR.data. Those core packages have all the main function of old dartR package that deals with input, conversion, reporting and filtering of data. Also some base function to analyse data (e.g. PCoA, Fst) are included.

Once the **dartRverse** package has been installed we can load the package to check which part of the **dartRverse** has been installed.

```{r, eval=FALSE}
library(dartRverse)
```

### install additional packages

Now we can install the additional packages that are part of the **dartRverse**. Depending on your needs you can install all of them or only the one you are interested.

For example if you are interested in additional functions to analyse population structure (e.g. run STRUCTURE or faststructure) you can install the **dartR.popgen** package. If you are interested in functions that support the simulation of data you can install the dartR.sim package.

You can check which packages are available and which of them you have installed by typing:

```{r, eval=FALSE}
dartRverse::dartRverse_install()

```

The currently available packages are:

-   **dartR.sim** (simulate SNP data).
-   **dartR.popgen** (run population genetic analysis).
-   **dartR.spatial** (run landscape genetic analysis).
-   **dartR.captive** (estimate relatedness, support captive breeding).
-   **dartR.sexlinked** (identify sex-linked markers, not ready yet).

So to install the **dartR.sim** simply type:

```{r, eval=FALSE}
install.packages("dartR.sim")
```

### Github repositories

We make all of our packages available via CRAN. The reason for this is that CRAN packages follow a stringent testing before they are allowed to be uploaded to CRAN and therefore are more likely to contain less errors then packages that are available on other repositories. Nevertheless we also make our packages available during development via github.

You can find the repositories under: <https://github.com/green-striped-gecko/dartR.base> \[for the dartR.base package\] and equivalent for the other packages.

The reason why you might want to install a package from github is that you want to use the latest version of the package. However, you should be aware that the packages on github are not tested and therefore might contain errors. Also the packages on github might be updated on a daily basis and therefore might change without notice.

We use different branches and they are reflecting different stages of development and majurity.

-   main (the main branch, which is equivalent to the current CRAN version)
-   dev (development branch, which has the latest functions that might be in the next CRAN version, but have not been tested yet)
-   dev_name (these are branches of our main developers and are used for testing and development of new functions. Installing functions from here might cause problems and should only be done if you know what you are doing)

**dartRverse** supports the installation of GitHub version of the packages using the following syntax:

```{r, eval=FALSE}

dartRverse_install(package = "dartR.base", rep = "github", branch = "dev")

```

This install the dev branch of **dartR.base** from CRAN. All main and dev branches are tested if they can be installed (and some additional error checks via): <https://github.com/green-striped-gecko/dartRverse>

Please note that you should provide the package repository (github/cran), the branch (main, dev,dev_name) and version number in case you want to report a bug. You can use the github methods to report issues or use our google group: <https://groups.google.com/d/forum/dartr>.

::: callout-note
![](images/task.png){#id .class width="48" height="48"} Due to CRAN requirements even after installing the dartRverse using this approach, some of the functions require additional installation of packages. This is not to tease users, it is because we want to make sure the packages do not fall over because of an incompatibility of one function (often users do not use all functions anyway). We are working on a command that installs all packages in one go for those users that want to have all functions available. However, this is not a priority at the moment. If you want to use a function and it is not available, please install the package that is required. If you are not sure which package is required, please check the documentation of the function or ask on our google group. We are happy to help. ;-)
:::

::: callout-important
![](images/pirat.png){#id .class width="48" height="48"} For the kioloa workshop we had quite a few last minute changes. Hence we will use the packages as installed on the posit cloud. If you want to run the workshop on your own machine, please install the lastest R \[ \>=4.3\], the lastest Rstudio \[\>=2023.12\] and the dev branch github version of the packages : dartR.base, dartR.data, dartR.sim, dartR.popgen, dartR.spatial, dartR.captive, dartR.sexlinked. \[e.g. installing via: `dartRverse_install(package = "dartR.base", rep = "github", branch = "dev")` \]
:::

## Using legacy **dartR**

For whatever reason you might want to use legacy **dartR**, instead of the **dartRverse** packages \[e.g. for initial testing\]. The good news is that both packages can be installed next to each other, but you need to make sure you detach the other package. This can be done in Rstudio via the package tab by unticking the packages. Please note the order you unloud packages is important. So first the non-core packages (dartR.sim, dartR.popgen, dartR.captive, dartR.spatial), then **dartRverse** followed by the core packages dartR.base and finally dartR.data. If you do not follow the correct order you get a warning message and it will not detach the package. If you want to use code, type:

```{r, eval=FALSE}
detach("package:dartR.sim", unload = TRUE)
detach("package:dartR.sexlinked", unload = TRUE)
detach("package:dartR.spatial", unload = TRUE)
detach("package:dartR.captive", unload = TRUE)
detach("package:dartR.popgen", unload = TRUE)
detach("package:dartRverse", unload = TRUE)
detach("package:dartR.base", unload = TRUE)
detach("package:dartR.data", unload = TRUE)
```

Now you can load the legacy **dartR** package and use it as before.

```{r, eval=FALSE}
library(dartR)
```

To unload **dartR** you can use the Packages tab as described before or the following code:

```{r, eval=FALSE}
detach("package:dartR", unload = TRUE)
detach("package:dartR.data", unload = TRUE)
```

## Using **dartRverse**

To use **dartRverse** you can simply load the package and use it as before.

```{r, eval=FALSE}
library(dartRverse)
```

