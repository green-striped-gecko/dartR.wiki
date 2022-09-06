## For WINDOWS

1. Download and install Rtools from [[here](https://cran.r-project.org/bin/windows/Rtools/rtools42/files/rtools42-5253-5107-signed.exe)]

2. Put the location of the Rtools make utilities on the PATH:
In the **R console** type:

> write('PATH="${RTOOLS40_HOME}\\usr\\bin;${PATH}"', file = "~/.Renviron", append = TRUE)

3. Install R package devtools
In the **R console** type:

> install.packages("devtools")

4. Install R package devtools

In the **R console** type:
> install.packages("devtools")

5. Install SNPRelate

In the **R console** type:
> library("devtools")

> install_github("zhengxwen/gdsfmt")

> install_github("zhengxwen/SNPRelate")

6. Install dartR

In the **R console** type:
> library(dartR)

> install.packages("dartR”)

7. Install all necessary packages for all dartR analyses.

In the **R console** type:
> gl.install.vanilla.dartR()


## For MACOS 

1. Install Command-Line tools

In the **Terminal app** type:
> xcode-select --install

2. Install homebrew

In the **Terminal app** type:
> ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

3. Add Homebrew to your PATH

In the **Terminal app** type:
> echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/m1/.zprofile
> eval "$(/opt/homebrew/bin/brew shellenv)"

4. Install compiler

In the **Terminal app** type:
> brew install gcc

5. Make a symlink from your gcc version to gcc

In the **Terminal app** type:
> ln -s gcc-12 gcc

6. Create a makevars file and put the path to libgfortran into FLIBS

In the **R console** type: 
> dir.create('~/.R')

and 

> write.table("FLIBS=`gfortran -print-search-dirs | grep '^libraries:' | sed 's|libraries: =||' | sed 's|:| -L|g' | sed 's|^|-L|'`", file='~/.R/Makevars',col.names = FALSE,row.names = FALSE,quote = FALSE)

7. Install R package devtools

In the **R console** type:
> install.packages("devtools")

8. Install SNPRelate

In the **R console** type:
> library("devtools")

> install_github("zhengxwen/gdsfmt")

> install_github("zhengxwen/SNPRelate")

9. Install dartR

In the **R console** type:
> library(dartR)

> install.packages("dartR”)

10. Install all necessary packages for all dartR analyses.

In the **R console** type:
> gl.install.vanilla.dartR()
