# Strontium-88 Rydberg Excitation Simulation Wiki 

Welcome to the Sr88-Rydberg-simulation wiki, please follow the instructions outlined in the README.md to install all the required packages to run the simulation

## Simulation Usage

When opening the GUI, you are greeted with the main page where the simulation parameters can be entered. 

The first step is to select your input types; this is done using the two dropdown lists at the top of the page. The first option allows you to select either the singlet 1D2 or triplet 3D3 as your target Rydberg state and the second allows you to choose how you would like to enter your laser parameters.

Select the first option to enter laser power and a laser diameter; this uses a circular beam profile to calculate the laser intensity and then the transition dipole matrix element to calculate the Rabi frequency. Select the second option if you would like to enter just a laser intensity or select the third if you would like to directly enter a Rabi frequency for each laser. The equations to the right show how the Rabi frequencies are calculated when entering laser parameters.

You do not need to fill in boxes that you are not using; for example if you selected to enter a Rabi frequency, you do not need to enter a laser power, laser intensity or diameter.

The text boxes below allow entry of the parameters of the system. These can be typed in manually using decimal numbers and powers of 10 via the E notation, or you can load in a previously saved set of parameters via the "Load CSV" button on the bottom toolbar, which will automatically fill out the text boxes. If you would like to save a set of parameters to use at a later time, use the "Save CSV" button and your parameters will be saved so that they can be loaded in again via "Load CSV". Please see the format of the parameter CSV files by looking at the file "test.csv". The "Clear" button will clear all filled textboxes on the page.

If you have chosen to enter either laser powers and diameters or laser intensities, there is a limit to the values of Rydberg n-level that you are able to choose, which is due to the availability of the transition dipole matrix elements in literature. These are limited to the values below and an error message will occur if the matrix element is not found.

**Sr-88 1D2 - n=20 to n=68**

**Sr-88 3D3 - n=24 to n=70**

The two checkboxes at the bottom allow selection of if you would like to include Doppler and transit time broadening mechanisms. To implement Doppler broadening you must have defined an oven temperature and beam divergence, however these are not required if Doppler is unchecked. Transit time broadening does not require a beam divergence but instead requires the entry of laser diameters and oven temperature. 

**Warning** - When including Doppler broadening, high resolutions will take a long time to plot due to each point requiring the calculation of an integral!

The maximum and minimum detunings allow you to choose the range over which your plot will be performed and the number of plotted points will define the resolution of the x-axis.

Once all parameters are entered, you can then choose to either plot transmission of the probe beam against probe beam detuning or steady state population of any of the three states against probe detuning. When selecting population, a window will appear allowing you to select which state population to plot. When the calculations are being performed, a progress bar will appear in the console/terminal giving an indication of how long the calculations and plot will take. This will vary from computer to computer.

When completed, the figure should render automatically and the save icon on the top toolbar will allow the figure to be saved as a .png file. If you would like to save the data that is used to plot the figure as a csv file, upon closing the figure, a message box will appear offering you the chance to save the data as a .csv so that it can be replotted or analysed at a later time.

The exit button on the bottom toolbar will close the application.

 