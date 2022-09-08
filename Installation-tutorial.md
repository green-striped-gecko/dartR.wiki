## For WINDOWS

1. Download and open the installation wizard of Rtools from [here](https://cran.r-project.org/bin/windows/Rtools/rtools42/files/rtools42-5253-5107-signed.exe). Rtools is a toolchain bundle used for building R packages from source (those that need compilation of C/C++ or Fortran code).

2. Install R package devtools by typing in the **R console**:
```r
install.packages("devtools")
```

3. Install SNPRelate by typing in the **R console**:
```r
library(devtools)
install_github("zhengxwen/gdsfmt")
install_github("zhengxwen/SNPRelate")
```

4. Install dartR by typing in the **R console**:
```r
install.packages("dartR")
```

5. Install all necessary packages for all dartR analyses by typing in the **R console**:
```r
library(dartR)
gl.install.vanilla.dartR()
```

## For MACOS 

1. Install Command-Line tools by typing in the **Terminal app**:
```
xcode-select --install
```

2. Install homebrew by typing in the **Terminal app**:
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

3. Add Homebrew to your PATH by typing in the **Terminal app**:

==> Next steps:
- Run these two commands in your terminal to add Homebrew to your PATH:
    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/m1/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)"

```
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/m1/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

4. Install compiler by typing in the **Terminal app**:
```
brew install gcc
```
gcc --version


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

Do you want to install from sources the package which needs compilation? (Yes/no/cancel) 

## For LINUX

1. Install R following [this tutorial ](https://docs.rstudio.com/resources/install-r/).

2. Users who need to compile R packages from source [e.g. package maintainers, or anyone installing packages with install.packages()] should also install the r-base-dev package.
Installing R packages not provided with Ubuntu first requires tools to compile the packages from source. These tools are installed via the R development package with.

sudo apt-get install r-base-dev

3. download rstudio 

sudo gdebi '/home/vdiuser/Downloads/rstudio-2022.07.1-554-amd64.deb' 

4.

sudo apt install libcurl4-openssl-dev libssl-dev libfontconfig1-dev libxml2-dev libharfbuzz-dev libfribidi-dev libfreetype6-dev libpng-dev libtiff5-dev libjpeg-dev gdal-bin proj-bin libgdal-dev libproj-dev
