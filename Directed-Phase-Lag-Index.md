<h1>Directed Phase Lag Index Parameters : </h1>
<ol>
<li>
Length of Analysis Segment: The whole length of the EEG data will be cut into segments and the dPLI will be calculated for each segment before getting averaged. The length in seconds need to be between 0 and the length of the EEG data.
</li>
<li>
Number of Permutations: The number of permutation correspond to the number of time the surrogate will be calculated. The number of permutations need to be greater than 0.
</li>
<li>
p Value for Surrogate Analysis: The p value will be used in the surrogate analysis to assess whether a given dPLI is significant or no.
</li>
<li>
Print check box: If this option is checked the pipeline will output a dPLI plot at the end of the analysis (fig. 22).
</li>
<li>
Save check box: If select the dPLI will be saved in the Directed Phase Lag Index directory. Also, a text file containing the input will be saved using the same name as the figure.
</li>
<li>
Reorder EEG data with custom order check box: If selected a pop-up window will appear
where you will be able to enter the order in which you want each channel to appear (fig. 20). The default order is from channel 1 to the last channel. Make sure that there is no duplicate and that there is the same number of channels as before.
</li>
</ol>
<h2>Bandpass Menu : </h2>
<p> In the bandpass menu you can select at which frequency you want to filter your EEG data in order to do the directed phase Lag Index analysis. If you select more than one frequency pass, the analysis will be repeated for each bandpass,</p>
<ul>
<li>
Full: Full band goes from 1Hz to 50Hz. 
</li>
<li>
Delta: Delta band goes from 1Hz to 4Hz.
</li>
<li>
Theta: Theta band goes from 4Hz to 8Hz. 
</li>
<li>
Alpha: Alpha band goes from 8Hz to 13Hz.
</li>
<li>
Beta: Beta band goes from 13Hz to 30Hz. 
</li>
<li>
Gamma: Gamma band goes from 30Hz to 50Hz.
</li>
</ul>
<h3>Directed Phase Lag Index Examples</h3>
<p>Up in a few...</p>