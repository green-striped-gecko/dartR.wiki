For mac

1. Install Command-Line tools
In the Terminal app type:
> xcode-select --install

Type ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" You’ll see messages in the Terminal explaining what you need to do to complete the installation process. You can learn more about Homebrew at the Homebrew website.

2. Install homebrew
Open the Terminal app and type:
> ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"


- Run these two commands in your terminal to add Homebrew to your PATH:
    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/m1/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)"


3. Install compiler
In the Terminal app type:
> brew install gcc

4. Make a symlink from your gcc version to gcc
In the Terminal app type:
> ln -s gcc-12 gcc


5. Create a makevars file and put the path to libgfortran into FLIBS
In the R console type 
> dir.create('~/.R')
> write.table("FLIBS=`gfortran -print-search-dirs | grep '^libraries:' | sed 's|libraries: =||' | sed 's|:| -L|g' | sed 's|^|-L|'`",file='~/.R/Makevars',col.names = FALSE,row.names = FALSE,quote = FALSE)


6. Install SNPRelate
In the R console type:
> install.packages("SNPRelate")
7. Install dartR
In the R console type:
> install.packages("dartR”)

programs with problems 
- rgdal
- dismo
- snp relate 
- qvalue
- terra 


 M1 Mac server


dir.create('~/.R')
write.table("FLIBS=`gfortran -print-search-dirs | grep '^libraries:' | sed 's|libraries: =||' | sed 's|:| -L|g' | sed 's|^|-L|'`",file='~/.R/Makevars',col.names = FALSE,row.names = FALSE,quote = FALSE)


install.packages("devtools")

library("devtools")
install_github("zhengxwen/gdsfmt")
install_github("zhengxwen/SNPRelate")
install.packages("dartR")
library(dartR)
gl.install.vanilla.dartR()

res <- gl.sim.WF.table()
res_2 <- gl.sim.WF.run(ref_table = res)

