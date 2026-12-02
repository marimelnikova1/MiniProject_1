Q1 AI USAGE

In the development of  this project, AI tool such as ChatGPT was used in order to assist us throughout the data analysis process of the given tasks. It was used for the following particular tasks:

-Consultation on the appropriate scientific methods and statistical formulas for analyzing the data to approach the investigated research questions; 
-Debugging errors and suggesting possible solutions to the occuring problems during coding;
-Assistance with the scientific interperation of raster plots/histograms/ statistical tables;
-Detailed explanation and development of Python code used for data analysis;
-Explaining Pandas functions for data inspection;
-Explaining the IQR method for outlier detection;
-Assisting with Git and GitHub commands.


Examples of important AI-generated code or suggestions:

-Suggestion of using a Gamma distribution for generating the inter-spike intervals for the irregular neuron based on the parametrs based on the desired mean inter-spike interval and coefficient of variation with the proper explanation of each step
-Suggestion of using not only the mentioned in the requirements for the project raster plots, but also ISI histograms to visualise and compare more efficiently the three different patterns of firing neurons
-Suggestion of using np.diff() and np.all() to check the model for the proper outcome which includes the right chronological order.
-Suggestion of using regular expressions (Regex) to extract storage types. This approach was independently verified using an alternative method based on a for loop. The regular expression method was retained in the final implementation. 

Verification of the results: 

In order to verify AI_generated code and suggestions, we ran the code in the work environment in Jupyter Notebook and examined the outputs we received. For example, when coding statistical values with the help of functions, we kept in mind the expected values and the models of them that we've already built, so seeing results (including the statictical analysis and plots) matching our assumptions, we could verify if the code was done right.

Although AI is a great tool for working with Python for data analysis and building models, it was necessary to check its suggestions and keep us involved in every step of the project. Some mistakes occured while working with AI on the project, for example, AI initially made a mistake when calculating the expected number of spikes for a regular firing pattern. It suggested that a 10 Hz firing rate over 5 seconds would produce 10 spikes. We corrected this calculation to the correct number which  is 50 spikes.

