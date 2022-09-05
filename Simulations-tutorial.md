# First you need to install a compiler if you don't have already one
# WINDOWS:
# 1. install Rtools from: https://cran.r-project.org/bin/windows/Rtools/rtools40.html
# 2. after installation, use the following command in the R console to put the 
# location of the Rtools make utilities (bash, make, etc) on the PATH:
# > write('PATH="${RTOOLS40_HOME}\\usr\\bin;${PATH}"', file = "~/.Renviron", append = TRUE)
# 3. Restart R, and verify that make can be found, which should show the path to
# your Rtools installation. you can verify this by typing in the console:
# Sys.which("make")
# and you should see:
# "C:\\rtools40\\usr\\bin\\make.exe"
# MAC
# Install Xcode command line tools. Execute the command xcode-select --install 
# on Terminal.
# LINUX
# Install gcc and related packages.
# In Ubuntu Linux, execute the command sudo apt-get install r-base-dev on 
# Terminal.
# Then you need to install dartR if you haven't installed it yet
install.packages("dartR")
# if you have problems installing dartR please try potential solutions as
# decribed in:
# https://github.com/green-striped-gecko/dartR
# Loading dartR
library(dartR)
##### INSTALLING dartR DEVELOPING VERSION ####
gl.install.vanilla.dartR(flavour = "dev")
# loading dartR and other packages needed for this script
library(dartR)
library(gganimate)
library(shinyBS)

##################################################
#### SIMULATIONS USING SHINY FOR VALUES INPUT #### 
##################################################
# first producing the reference table which has the information for each locus. 
# Click on the RUN button at the end when finish selecting the variable values
# this table can be modified "by hand" by the user if required
ref_table <- gl.sim.WF.table()
# then running the simulations
# The C++ functions of the simulations are compiled the first time the 
# simulations are run, so the simulations take a bit more the first time
# Click on the RUN button at the end when finish selecting the variable values
res_sim <- gl.sim.WF.run(ref_table=ref_table)

##################################################
#### SIMULATIONS USING FILES FOR VALUES INPUT ####
##################################################
# producing the reference table 
ref_table <- gl.sim.WF.table(file_var="ref_variables.csv",interactive_vars = FALSE)
# running simulations
res_sim <- gl.sim.WF.run(file_var = "sim_variables.csv",ref_table=ref_table, interactive_vars = FALSE)

#######################################################
#### SIMULATIONS USING FILES AND THE FUNCTION ITSELF FOR VALUES INPUT ##
#######################################################
ref_table <- gl.sim.WF.table(file_var="ref_variables.csv",interactive_vars = FALSE, seed =98687,
                             chunk_neutral_loci=20
                             )
# running simulations
# simulations with dispersal 
# the simulation with the default values, simulates populations with a ratio of
# effective population size (Ne) / census population size (Nc) equal to 1. This
# ratio can be modified by the user using the variable variance_offspring_phase2
res_sim <- gl.sim.WF.run(file_var = "sim_variables.csv",ref_table=ref_table, interactive_vars = FALSE, seed =969869,  
                         gen_number_phase2 = 70, 
                         number_pops_phase2 = 2, 
                         dispersal_phase2 = TRUE,
                         number_transfers_phase2 = 1,
                         transfer_each_gen_phase2 = 4,
                         population_size_phase2 = "50 50"                         )

###############################################################
#### COMPARING SIMULATIONS AGAINST THEORETICAL EXPECTATIONS ###
###############################################################
res_diag <- gl.diagnostics.sim(x=res_sim,pop_he = 1, pops_fst= c(1,2),Ne="50 50")

# In the first plot (Heterozygosity vs generations), population 1 loses
# heterozygosity at a lower rate as it would have an Ne ~ 87.5 instead of 50
# because high dispersal increases Ne.

# In the  second plot (FST vs generations), the function uses the variable 
# values used in the simulations, which are stored in the genlight object, to
# calculate the theoretical FST (green horizontal line) and the theoretical 
# number of generations required to reach FST equilibrium (blue vertical line)

# If you run again the simulations with dispersal_phase2 = FALSE, you will see
# that population 1 loses heterozygosity as expected
###############################################################
#### USING A GENLIGHT OBJECT AS INPUT FOR THE SIMULATIONS #####
###############################################################
# using real dataset 
real_data <- platypus.gl
# filtering on call rate
real_data <- gl.filter.callrate(real_data,threshold = 1,verbose=0, plot.out = FALSE)
#assigning SNP position
position(real_data) <- seq(1,10000000,10000000/nLoc(real_data))
#assigning dummy chromosome name 
chromosome(real_data) <- rep("1",nLoc(real_data))
# running the simulations by changing variable values within the function
ref_table <- gl.sim.WF.table(file_var="ref_variables.csv",interactive_vars = FALSE, seed = 9813,
                             x = real_data,
                             real_loc=TRUE,
                             real_freq=TRUE,
                             chromosome_name=	"1"
)

# running simulations
res_sim <- gl.sim.WF.run(file_var = "sim_variables.csv",ref_table=ref_table, interactive_vars = FALSE, seed = 78973,
                         sample_percent = 100,
                         x = real_data,
                         real_pops =	TRUE,
                         real_pop_size =	TRUE,
                         real_loc =	TRUE,
                         real_freq = TRUE,
                         chromosome_name=	"1",
                         gen_number_phase2 =1
                         
)

# Visualising simulation with  PCA 
# simulations at generation 1
sims_test <- res_sim[[1]][[1]]
pcoa_sim <- gl.pcoa(sims_test,nfactors=2,verbose=0,plot.out = FALSE)
plot_sim <- gl.pcoa.plot(pcoa_sim,sims_test)

# real dataset
pcoa_real <- gl.pcoa(real_data,nfactors=2,verbose=0,plot.out = FALSE)
plot_real <- gl.pcoa.plot(pcoa_real,real_data)

# from the plots we can see that simulated dataset replicates the patterns in 
# the real dataset. 

##################################################################
##### USING TABLE TO MODIFY DISPERSAL ####
# creating the reference table for the simulations
res <- gl.sim.WF.table(file_var="ref_variables.csv",
                       interactive_vars = FALSE,
                       loci_deleterious =	100,
                       loci_advantageous = 5,
                       loci_mut_del =	1000,
                       loci_mut_adv	= 50)

# creating a table to modify dispersal rate between specific populations 
# this table can be modified by the user "by hand" if required
gl.sim.create_dispersal(number_pops=4,
                        dispersal_type = "line",
                        number_transfers = 1,
                        transfer_each_gen = 5,
                        outpath = getwd(),
                        outfile = "dispersal_table.csv") 

# running the simulations
res2 <- gl.sim.WF.run(file_var="sim_variables.csv",
                      ref_table = res,
                      file_dispersal = "dispersal_table.csv",
                      every_gen = 10,
                      sample_percent = 20,
                      interactive_vars = FALSE,
                      gen_number_phase2	= 100,
                      number_pops_phase2 = 4,
                      population_size_phase2=	"50 50 50 50",
                      dispersal_phase2 = TRUE,
                      dispersal_type_phase2	= "line",
                      selection_phase2 =	TRUE,
                      mutation =	TRUE,
                      mut_rate =	0.1
                      )

#########################################
#### PCA ANIMATION WITH SIMULATIONS #####
#########################################
# producing PCA animation
# subsetting first iteration of the simulations
sims <- res2[[1]]
# using lapply to analyses each generation of the simulations
pcoa <- lapply(sims,gl.pcoa,nfactors=2,verbose=0,plot.out = FALSE)
anim <- gl.pcoa.plot(glPca=pcoa,x=sims)
# playing the animation
animate(anim,nframes=50,duration=10)
