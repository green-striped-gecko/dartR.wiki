Simulations in dartR

Overview

Computer simulations are powerful tools for understanding complex evolutionary and genetic processes and their relationships to ecological processes and can be used, for example, to predict complex scenarios involving the interaction between evolutionary forces or evaluate the plausibility of alternative hypotheses or, validate and 
evaluate genetic methods (Hoban et al., 2012). 

We developed in dartR a realistic simulation model that can be parameterised with real-life genetic characteristics such as the number, location, allele frequency and the distribution of fitness effects (selection coefficients and dominance) of loci under selection. In the simulation model, recombination is accurately modelled, and it is possible to use real recombination maps as input.

Some of the main characteristics of the simulation model are:
- The number of loci, individuals, and populations to be simulated are only limited by computing resources.
- The ratio between effective population size and census population size can be easily controlled.
- The output of the simulations are genlight objects for each generation or a subset of generations, which can be analysed seamlessly with several other dartR functions.

The simulation model has been rigorously tested, validated and documented (see here). 

Performing simulations

The obvious first step is to have installed R, RStudio and dartR on your computer. Check out our installation tutorial for this process here. 

Running the basic simulations involves the use of two dartR functions: 
- gl.sim.WF.table which produces a reference table with values for 8 variables for each the loci to be simulated.
- gl.sim.WF.run which runs the actual simulations. 

Producing the reference table 

The reference table produced by the function gl.sim.WF.table contains the 8 following variables for each of the loci to be simulated:

1. q - initial allele frequency.
2. h - dominance coefficient.
3. s - selection coefficient.
4. c - recombination rate.
5. loc_bp - chromosome location in base pairs.
6. loc_cM - chromosome location in centiMorgans.
7. chr_name - chromosome name.
8. type - SNP type.

An example of this table is below. 

There are three options in which we can submit the values of the parameters into the function to produce this table.

1. Interactive option 

If the function is run without any parameter (i.e. using the default values), an interactive window will be displayed in which we can specify the values of the parameters to create the table. When you are finished selecting the variable values, click on the RUN button at the bottom of the window. 

Information about each variable will be displayed if you hover over the variable name. Note that it might be necessary to call first: 'library(shinyBS)' for the information to be displayed.

'''r
library(dartR)
library(shinyBS)
ref_table <- gl.sim.WF.table()
'''

The interactive window looks like this:

2. File option

In this option a CSV file can be used as template to specify the values of the parameters to produce the reference table. The name of this template is "ref_variables.csv".  

This template can be downloaded from here or you can locate the file included with dartR by typing in the R console:

'''r
system.file('extdata', 'ref_variables.csv', package ='dartR')
'''

Here is a screenshot of this template.

The values of the variables can be modified using the third column (“value”) of this file. To make things easier, this file should be located in your working directory. 

In this option, we use the function parameter "file_var" to specify that we are using the file "ref_variables.csv" as input and turn off the interactive window by using interactive_vars = FALSE.

'''r
ref_table <- gl.sim.WF.table(file_var="ref_variables.csv", interactive_vars = FALSE)
'''

3. 

The reference table can be modified "by hand" by the user if required. 



Then running the simulations
 
The C++ functions of the simulations are compiled the first time the simulations are run, so the simulations take a bit more the first time.

Click on the RUN button at the end when finish selecting the variable values

>res_sim <- gl.sim.WF.run(ref_table=ref_table)



Running simulations

> res_sim <- gl.sim.WF.run(file_var = "sim_variables.csv",ref_table=ref_table, interactive_vars = FALSE)

#### SIMULATIONS USING FILES AND THE FUNCTION ITSELF FOR VALUES INPUT ##

> ref_table <- gl.sim.WF.table(file_var="ref_variables.csv",interactive_vars = FALSE, seed =98687, chunk_neutral_loci=20)

Running simulations
Simulations with dispersal 
The simulation with the default values, simulates populations with a ratio of effective population size (Ne) / census population size (Nc) equal to 1. This ratio can be modified by the user using the variable variance_offspring_phase2

> res_sim <- gl.sim.WF.run(file_var = "sim_variables.csv",ref_table=ref_table, interactive_vars = FALSE, seed =969869, gen_number_phase2 = 70, number_pops_phase2 = 2,  dispersal_phase2 = TRUE, number_transfers_phase2 = 1,  transfer_each_gen_phase2 = 4, population_size_phase2 = "50 50")

#### COMPARING SIMULATIONS AGAINST THEORETICAL EXPECTATIONS

> res_diag <- gl.diagnostics.sim(x=res_sim,pop_he = 1, pops_fst= c(1,2),Ne="50 50")

In the first plot (Heterozygosity vs generations), population 1 loses heterozygosity at a lower rate as it would have an Ne ~ 87.5 instead of 50 because high dispersal increases Ne.

In the  second plot (FST vs generations), the function uses the variable values used in the simulations, which are stored in the genlight object, to calculate the theoretical FST (green horizontal line) and the theoretical number of generations required to reach FST equilibrium (blue vertical line).

If you run again the simulations with dispersal_phase2 = FALSE, you will see that population 1 loses heterozygosity as expected

#### USING A GENLIGHT OBJECT AS INPUT FOR THE SIMULATIONS

Using a real dataset 

> real_data <- platypus.gl

Filtering on call rate

> real_data <- gl.filter.callrate(real_data,threshold = 1,verbose=0, plot.out = FALSE)

Assigning SNP position

> position(real_data) <- seq(1,10000000,10000000/nLoc(real_data))

Assigning dummy chromosome name 

> chromosome(real_data) <- rep("1",nLoc(real_data))

Running the simulations by changing variable values within the function

> ref_table <- gl.sim.WF.table(file_var="ref_variables.csv",interactive_vars = FALSE, seed = 9813,x = real_data, real_loc=TRUE,real_freq=TRUE,chromosome_name="1")

#### Running simulations

> res_sim <- gl.sim.WF.run(file_var = "sim_variables.csv",ref_table=ref_table, interactive_vars = FALSE, seed = 78973,
sample_percent = 100,x = real_data,real_pops = TRUE,real_pop_size = TRUE,real_loc = TRUE, real_freq = TRUE, chromosome_name= "1", gen_number_phase2 =1)

#### Visualising simulation with  PCA 
simulations at generation 1
> sims_test <- res_sim[[1]][[1]]
> pcoa_sim <- gl.pcoa(sims_test,nfactors=2,verbose=0,plot.out = FALSE)
> plot_sim <- gl.pcoa.plot(pcoa_sim,sims_test)

#### Real dataset
> pcoa_real <- gl.pcoa(real_data,nfactors=2,verbose=0,plot.out = FALSE)
> plot_real <- gl.pcoa.plot(pcoa_real,real_data)

From the plots we can see that simulated dataset replicates the patterns in the real dataset. 

#### USING TABLE TO MODIFY DISPERSAL 
creating the reference table for the simulations

> res <- gl.sim.WF.table(file_var="ref_variables.csv", interactive_vars = FALSE,loci_deleterious = 100, loci_advantageous = 5,loci_mut_del = 1000, oci_mut_adv = 50)

Creating a table to modify dispersal rate between specific populations. This table can be modified by the user "by hand" if required.

> gl.sim.create_dispersal(number_pops=4,
 dispersal_type = "line",number_transfers = 1,transfer_each_gen = 5, outpath = getwd(),outfile = dispersal_table.csv") 

Running the simulations
> res2 <- gl.sim.WF.run(file_var="sim_variables.csv", ref_table = res, file_dispersal = "dispersal_table.csv",
every_gen = 10, sample_percent = 20,interactive_vars = FALSE, gen_number_phase2 = 100, number_pops_phase2 = 4,population_size_phase2= "50 50 50 50", dispersal_phase2 = TRUE, dispersal_type_phase2 = mutation = TRUE,mut_rate = 0.1)

#### PCA ANIMATION WITH SIMULATIONS 

Producing PCA animation
Subsetting first iteration of the simulations

> sims <- res2[[1]]

Using lapply to analyse each generation of the simulations.

> pcoa <- lapply(sims,gl.pcoa,nfactors=2,verbose=0,plot.out = FALSE)
> anim <- gl.pcoa.plot(glPca=pcoa,x=sims)

Playing the animation

> animate(anim,nframes=50,duration=10)
