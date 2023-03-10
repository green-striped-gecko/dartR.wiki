## For **WINDOWS**

1. Download and install **R** from [here](https://cran.r-project.org/bin/windows/base/).

2. Download and install **RStudio** from [here](https://www.rstudio.com/products/rstudio/download/#download).

3. Download and install **Rtools** from [here](https://cran.r-project.org/bin/windows/Rtools/rtools42/files/rtools42-5253-5107-signed.exe). **Rtools** is a toolchain bundle used for building R packages from source (those that need compilation of C/C++ or Fortran code).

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

6. Install **dartR** by typing in the **R console**:
```r
install.packages("dartR")
```

7. Install all necessary packages for all **dartR** analyses by typing in the **R console**:
```r
library(dartR)
gl.install.vanilla.dartR()
```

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

14. Install **dartR** by typing the command below in the **R console**. If you are prompted if you want to install from source type: **Yes**. If installation was successful you should see that the last message is `DONE (dartR)`.
```r
install.packages("dartR")
```

15. Install all necessary packages for all **dartR** analyses by typing the commands in the **R console**. If you are prompted if you want to install from source type: Yes.
```r
library(dartR)
gl.install.vanilla.dartR()
```

**We are done!!!**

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

11. Install **dartR** by typing in the **R console**:
```r
install.packages("dartR")
```

12. Install all necessary packages for all **dartR** analyses by typing in the **R console**:
```r
library(dartR)
gl.install.vanilla.dartR()
```

**We are done!!!**
