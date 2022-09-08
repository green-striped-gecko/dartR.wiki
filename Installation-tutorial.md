## For WINDOWS

1. Download and then open the **Rtools** installer from [here](https://cran.r-project.org/bin/windows/Rtools/rtools42/files/rtools42-5253-5107-signed.exe). Rtools is a toolchain bundle used for building R packages from source (those that need compilation of C/C++ or Fortran code).

2. Install the R package **devtools** by typing in the **R console**:
```r
install.packages("devtools")
```

3. Install the R package **SNPRelate** by typing in the **R console**:
```r
library(devtools)
install_github("zhengxwen/gdsfmt")
install_github("zhengxwen/SNPRelate")
```

4. Install **dartR** by typing in the **R console**:
```r
install.packages("dartR")
```

5. Install all necessary packages for all **dartR** analyses by typing in the **R console**:
```r
library(dartR)
gl.install.vanilla.dartR()
```

## For MACOS 

1. Install **Command-Line tools** by typing in the **Terminal app**:
```
xcode-select --install
```

2. Install **Homebrew** by typing in the **Terminal app**:
**Homebrew** is a management system that simplifies the installation of software on macOS and Linux.
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

3. Add **Homebrew** to your PATH. After installing **Homebrew** you will see that the last message is "==> Next steps:". Follow these instructions which should be something similar to:
```
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/m1/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

4. Install compiler by typing in the **Terminal app**:
```
brew install gcc
```

5. Check the version of gcc

5. Make a symlink from your gcc version to GCC by typing in the **Terminal app**:
```
ln -s gcc-13 gcc
```

6. Create a makevars file and put the path to libgfortran into FLIBS by typing in the **R console**:
```r
dir.create('~/.R')
write.table("FLIBS=`gfortran -print-search-dirs | grep '^libraries:' | sed 's|libraries: =||' | sed 's|:| -L|g' | sed 's|^|-L|'`", file='~/.R/Makevars',col.names = FALSE,row.names = FALSE,quote = FALSE)
```

7. Install R package devtools by typing in the **R console**:
```r
install.packages("devtools")
```

8. Install SNPRelate by typing in the **R console**:
```r
library(devtools)
install_github("zhengxwen/gdsfmt")
install_github("zhengxwen/SNPRelate")
```

9. Install dartR by typing in the **R console**:
```r
install.packages("dartR")
```

10. Install all necessary packages for all dartR analyses by typing in the **R console**:
```r
library(dartR)
gl.install.vanilla.dartR()
```
## For LINUX

1. Install R following [this tutorial ](https://docs.rstudio.com/resources/install-r/).

2. Install the `r-base-dev` package to compile R packages from source (those that need compilation of C/C++ or Fortran code).
```
sudo apt-get install r-base-dev
```

3. Download RStudio 
```
sudo gdebi '/home/vdiuser/Downloads/rstudio-2022.07.1-554-amd64.deb' 
```

4.

sudo apt install libcurl4-openssl-dev libssl-dev libfontconfig1-dev libxml2-dev libharfbuzz-dev libfribidi-dev libfreetype6-dev libpng-dev libtiff5-dev libjpeg-dev gdal-bin proj-bin libgdal-dev libproj-dev
