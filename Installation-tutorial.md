## For WINDOWS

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

## For MACOS 

1. Download and install **R** from [here](https://cran.r-project.org/bin/macosx/).

2. Download and install **RStudio** from [here](https://www.rstudio.com/products/rstudio/download/#download).

3. Install **Command-Line tools** by typing in the **Terminal app**:
```
xcode-select --install
```

4. Install **Homebrew** by typing in the **Terminal app** the code below. **Homebrew** is a management system that simplifies the installation of software on macOS and Linux.
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

5. Add **Homebrew** to your PATH. After installing **Homebrew** you will see that the last message is "==> Next steps:" which describes further instructions. Follow these instructions and type them in the **Terminal app**. These instructions should be something similar to:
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

8. Make a **symlink** (a symbolic link that points to another file or folder on your computer) from your GCC version to gcc using the **Terminal app**. Use the GCC version you checked in the previous step and replace it by the `X` in the below command.
```
ln -s gcc-X gcc
```

9. Create a makevars file and put the path to libgfortran into FLIBS. Open **RStudio** and type in the **R console**:
```r
dir.create('~/.R')
write.table("FLIBS=`gfortran -print-search-dirs | grep '^libraries:' | sed 's|libraries: =||' | sed 's|:| -L|g' | sed 's|^|-L|'`", file='~/.R/Makevars',col.names = FALSE,row.names = FALSE,quote = FALSE)
```

10. Install R package **devtools** by typing in the **R console**:
```r
install.packages("devtools")
```

11. Install **SNPRelate** by typing in the **R console**:
```r
library(devtools)
install_github("zhengxwen/gdsfmt")
install_github("zhengxwen/SNPRelate")
```

12. Install **dartR** by typing in the **R console**:
```r
install.packages("dartR")
```

13. Install all necessary packages for all **dartR** analyses by typing in the **R console**:
```r
library(dartR)
gl.install.vanilla.dartR()
```
## For LINUX (ubuntu-20.04)

1. Install R by following [these instructions](https://docs.rstudio.com/resources/install-r/).

3. Install the **r-base-dev** package by typing in **Terminal** the code below. This package compiles R packages from source (those that need compilation of C/C++ or Fortran code).
```
sudo apt-get install r-base-dev
```

2. Download **RStudio** from [here](https://www.rstudio.com/products/rstudio/download/#download).

3. Install **RStudio** using the below code in **Terminal** specifying the location of the file that you downloaded in the previous step, for example: 
```
sudo gdebi '/home/vdiuser/Downloads/rstudio-2022.07.1-554-amd64.deb' 
```

3. Install **RStudio** using the below code in **Terminal** specifying the location of the file that you downloaded in the previous step, for example: 

3. Tell **RStudio** where to find the **R** executable using the below code in **Terminal** specifying the location of the **R** executable that you installed in the first step, for example: 
```
export RSTUDIO_WHICH_R='/opt/R/4.1.3/bin/R'
```

4. Install the various packages that are required in LINUX by typing in the Terminal:
```
sudo apt install libcurl4-openssl-dev libssl-dev libfontconfig1-dev libxml2-dev libharfbuzz-dev libfribidi-dev libfreetype6-dev libpng-dev libtiff5-dev libjpeg-dev gdal-bin proj-bin libgdal-dev libproj-dev
```

5. Install R package **devtools** by typing in the **R console**:
```r
install.packages("devtools")
```

6. Install **SNPRelate** by typing in the **R console**:
```r
library(devtools)
install_github("zhengxwen/gdsfmt")
install_github("zhengxwen/SNPRelate")
```

7. Install **dartR** by typing in the **R console**:
```r
install.packages("dartR")
```

8. Install all necessary packages for all **dartR** analyses by typing in the **R console**:
```r
library(dartR)
gl.install.vanilla.dartR()
```