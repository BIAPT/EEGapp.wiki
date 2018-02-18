<h1>Command Line Functions: </h1>
<p>If for some reasons you wish to use the analysis techniques without having to deal with the graphical user interface you can. To do so you only need to install EEGapp and call functions that are bundled with the package. Beware that no input checking is done before executing the analysis techniques. </p>
<h2>Spectrogram and Topographic Map:</h2> 
<p>errors = spectopo_eegapp(EEG,fp,tso,frequencies,timeBandwidth,numberTaper,windowLength,stepSize)
<h3>Input:</h3>
<ul>
<li>EEG = eeg structure file coming from eeglab</li>
<li>fp = frequency pass, two numbers corresponding to a low pass and an high pass given like this [a b] </li>
<li>tso = temporal smoothing median filter order, used to reduce the noise in the spectrogram</li>
<li> frequencies = used to plot the topographic map, will plot up to 4 frequencies.</li>
<li> timeBandwith and numberTaper = see documentation </li>
<li>windowLength = length of the window over which the spectrum will be calculated</li>
<li>stepSize = the step length over which to move the window.</li>
</ul>
<h3>Output:</h3>
<p>errors = 0 if an error occurred and 1 if not. Will also print a plot of the spectrogram and of the topographic map. </p>

<h2>Phase Amplitude Coupling:</h2>
<p>errors = pac_eegapp(EEG,channels,window_length,numberOfBin,LFO_bp,HFO_bp) </p>
<h3>Input:</h3>
<ul>
<li>EEG = eeg structure file coming from eeglab</li>
<li> channels = a vector containing all channels to analyze </li>
<li> windows_length = length of the windows of data to calculate the pac.</li>
<li> numberOfBin = number of bins to categorize the different phases. </li>
<li> LFO_bp = Low Frequencies Oscillation bandpass. Two numbers a low pass and an high pass given like this [a b]</li> <li> HFO_bp = High Frequencies Oscillation bandpass. Two numbers a low pass and an high pass given like this [a b]</li> 
</ul>
<h3>Output:</h3> 
<p>errors = 0 if an error occurred and 1 if not. Will also print a plot of the phase amplitude coupling using imagesc. </p>

<h2>Coherence:</h2>
<p>errors = coherence_eegapp(EEG,from,to,bandpass)</p> 
<h3>Input:</h3> 
<ul>
<li>EEG = eeg structure file coming from eeglab </li>
<li>from = a vector containing channels number </li>
<li> to = a vector containing channels number </li>
<li> bandpass = a string: full, alpha, beta, gamma, theta or delta. </li>
</ul>
<h3>Output:</h3> 
<p>errors = 0 if an error occurred and 1 if not. Will also print a plot of the coherence between channels from and to. </p>

<h2>Phase Lag Index:</h2>
<p>errors = pli_eegapp(EEG,data_length,permutation,p_value,bandpass,custom_order) </p>
<h3>Input:</h3> 
<ul>
<li>EEG = eeg structure file coming from eeglab</li>
<li>data_length = length of the windows of data to calculate the pli.</li>
<li>permutation = number of permutation to do the surrogate data analysis.</li>
<li>p_value = ranging from 0 to 1.</li>
<li>bandpass = a string: full, alpha, beta, gamma, theta or delta.</li>
<li>custom_order = a vector containing all channels in a particular ordering</li>
</ul>
<h3>Output:</h3>
<p>errors = 0 if an error occurred and 1 if not. Will also print a plot of the pli.</p>

<h2>Directed Phase Lag Index:</h2> 
<p>errors = dpli_eegapp(EEG,data_length,permutation,p_value,bandpass,custom_order)</p>
<h3>Input:</h3> 
<ul>
<li>EEG = eeg structure file coming from eeglab</li>
<li>data_length = length of the windows of data to calculate the dpli.</li>
<li>permutation = number of permutation to do the surrogate data analysis.</li>
<li>p_value = ranging from 0 to 1.</li>
<li>bandpass = a string: full, alpha, beta, gamma, theta or delta.</li>
<li>custom_order = a vector containing all channels in a particular ordering</li>
</ul>
<h3>Output:</h3>
<p>errors = 0 if an error occurred and 1 if not error Will also print a plot of the dpli.</p>
<h2>Symbolic Transfer Entropy:</h2>
<p>ste_struct = ste_eegapp(EEG,winsize,NumWin,from,to,bandpass,dim,tau) </p>
<h3>Input:</h3> 
<ul>
<li>EEG = eeg structure file coming from eeglab</li>
<li>winsize = size of the windows to calculate ste.</li>
<li>NumWin = number of windows to calculate ste.</li>
<li>from = a vector containing channels number</li>
<li>to = a vector containing channels number</li>
<li>bandpass = a string: full, alpha, beta, gamma, theta or delta. dim and tau = see documentation.</li> 
</ul>
<h3>Output:</h3>
<p>ste_struct = structure containing the ste data. Will be equal to 0 if there was an error. </p>
<h2>Graph Theory:</h2> 
<p>graph_struct = graph_eegapp(EEG,network_thresh,win,bandpass) </p>
<h3>Input:</h3> 
<ul>
<li>EEG = eeg structure file coming from eeglab </li>
<li>network_thresh = number ranging from 0 to 100, used to construct a binary matrix </li>
<li>win = The length in seconds of the each segments that will be used in the analysis. </li>
<li> bandpass = a string : full, alpha, beta, gamma, theta or delta. </li>
</ul>
<h3>Output:</h3> 
<p>graph_struct = a structure containing 5 properties of the graph. Will return a 0 if there was an error.</p> 
 
<i>For more information type help name of the function in MATLAB</i>