# Residential_Peak_Load_Model

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% Written by Conor Murphy-Ffrench on 26/04/2026 as part of a ME in
% Mechanical Engineering Thesis in University College Dublin
%
% Supervisor: Full Prof. James O'Donnell
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%


This is an instruction file for the Residential peak load model. Please read before use.

The global optimisation toolbox and toolbox are required to run this model. Please ensure they are downloaded before use.

The model has a directory in which you must download and ensure all files have been added to the path inside you matlab file menu, as the script and function files call data in multiple folders across the directory. 

----------------------------------------------------------------------------------------
How to use:

There are two functions which can be called in this directory. Both functions are described below.
--------------------------
Function 1 - Peak_Load_model(Model_Type, Archetype_Name ,BER_Type, Heating_Type, Occ_Type,Weather_File)   %%%(case sensitive) %%%

This function is used to create a year long electrical load profile for 840 archetypes representaive of the Irish Building Stock.

Inputs:
%  Model_Type = string with options 'Single' or 'Multi'
%  Archetype_Name = string with options 'ALL', 'Bungalow', 'Detached', 'Semi-D', 'Mid-Terrace', 'Top-Apt', 'Gnd-Apt', 'Mid-Apt'
%  BER_Type = string with options 'ALL' or 'A1' to 'G'
%  Heating_Type = string with options 'ALL', 'E' for Electric, 'G' for Fossil Fuel
%  Occ_Type = real scalar with options 1 to 4, or 0 for all
%  Weather_File = string containing the weather file name including .csv (This must be a TMYx weather file in EPW csv format)

Outputs:
Output for Multi option is a .csv file contain 840 column vectors containing the year long electrical power consumption in 10 minute resolution for each archetype. A second .csv file which showing just the archetypes peak load for the design day (January 8th)

Output for Single option is the yearly electricity consumption in kwh/year for each sub-model and a plot of the design day January 8th.

--------------------------

Function 2: Substation_mapping(ArchetypeCounts_filename,Peak_day_filename)

This function is used to calculate the peak power for a set of given substations and total peak across all given substations

Inputs:
% ArchetypeCounts_filename = string containing the name of the archetype counts file including .csv
% Peak_day_filename = string containing the name of peak day archetypes (144x840) file including .csv found using the Peak_Load_model function

Outputs:

Output 1: A .csv file called ArchetypeCounts_With_Peak_Power.csv which is a copy of the archetype counts input file with an additional row added for peak power of each archetype in that substation.

Output 2: A .csv file called Substation_Peak_Summary.csv which is a list of individual substation peaks. It also includes the total peak of the county (Not the sum of substation peaks)

Output 3: Is a display in MATLAB command window showing the number of substations, the top 10 substations and there peak values in kw, the county peak load in MW and a message confirming the saved output file names.
-----------------------------------------------------------------
Inputs CSVs:

You will see a folder called Inputs_CSVs. This is where all default data is stored. 

Occupancy_profile_Dir is where the zone occupancy profiles are stored.

Weather_Profile_Dir is where the weather file is stored. Default set to Carlow. Additionally the solar declination and altitude file is stored here. 

Parameter Files is where the CSV files contains archetype specific, BER specific and study wide parameters are stored alongside appliance use probability files. 

The format of the CSV files are rigid and should not be changed unless the user is willing to edit the corresponding code.

 The data found in each file and the purpose/layout of each sub-model is explained in the accompanying thesis "Peak load profiles for Irish Representative Archetypes".

------------------------------------------------------------------
Help files for each script have been created. Extensive comments have been added throughout the code for easier reading and understanding. 

Disclaimer: This model is created as part of a masters thesis and not for commercial use. Any errors or assumptions have been laid out in the associated thesis work. 
