<h1>Symbolic Transfer Entropy Parameters : </h1>
<ol>
<li>
Windows Size: Windows size used to calculate each segment for the symbolic transfer entropy analysis.
</li>
<li>
Number of Windows: Number of windows of the given size inputted above. Make sure the numbers of windows times the windows size is not greater than the length of the EEG.
</li>
<li>
Source Channels: The channels from which a signal could originate.
</li>
<li>
Sink Channels: The channels that receive could receive a signal from the source channels.
</li>
<li>
Dim: Dim represent the embedding dimension2.
</li>
<li>
Tau: Tau represent the time delay2. Both variables are used to convert the transfer entropy into its symbolic form.
</li>
<li>
Print check box: If this is selected when the pipeline will be done computing the symbolic transfer entropy it will output it on the screen in the command windows. Because the output of this analysis technique is a structure file the output might get messy and span a great length of the command windows.
</li>
<li>
Save check box: When done, the pipeline will
save the Symbolic Transfer Entropy data as a structure file in two form (fig. 24). The first form is a long storage form looking like this
BandpassDay-month-year_time_ste.mat and another one that is short term and that will be overwritten each time a STE analysis with a same bandpass will be done. It will look like this: Bandpassste.mat. Also, a text file containing the input will be saved using the same name as the structure.
</li>
</ol>
<h2>Bandpass Menu : </h2>
<p> In the bandpass menu you can select at which frequency you want to filter your EEG data in order to do the Symbolic Transfer Entropy analysis. If you select more than one frequency pass, the analysis will be repeated for each bandpass,</p>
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
<h3>Symbolic Transfer Entropy Examples</h3>
<p>Up in a few...</p>