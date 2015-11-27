The content of this web page is associated with the publication:

**Automated high-throughput characterization of single neurons by means of simplified spiking neuron models**

_C. Pozzorini*, S. Mensi*, O. Hagens, R. Naud, C. Koch and W. Gerstner_

PLOS Computational Biology 2015




Download the Python code from the _./src_ directory as well as the current-clamp recordings (acquired by O. Hagens) from an L5 Pyr neuron of the mouse somatosensory cortex. The data are stored in the _./data/gif_test_ have been collected according to the following experimental protocol (further details on the experimental methods can be found in the original manuscript).

![](https://github.com/pozzorin/GIFFittingToolbox/blob/master/wikifigs/exp_protocol.png)

The folder _./src_ contains several .py files. The file _Main_TestGIF.py_ explains how the code can be used to fit a GIF model to the experimental data in_./data/gif_test_. To run the code, open a terminal and type:

    python Main_TestGIF.py

During the first execution, some files will be compiled (ignore the warnings).

 

To write a new script, follow this simple 4-step procedure:

* [Step 1: Load experimental data](https://github.com/pozzorin/GIFFittingToolbox/wiki/Step-1:-Load-experimental-data)
* [Step 2: Perform Active Electrode Compensation (data preprocessing)](https://github.com/pozzorin/GIFFittingToolbox/wiki/Step-2:-Perform-Active-Electrode-Compensation)
* [Step 3: Fit a GIF model to the data](https://github.com/pozzorin/GIFFittingToolbox/wiki/Perform-Active-Electrode-Compensation-(data-preprocessing))
* [Step 4: Evaluate the GIF model performance](https://github.com/pozzorin/GIFFittingToolbox/wiki/Step-4:-Performance-evaluation)
 

The mathematical details of the computational methods implemented in the code are provided in the [original manuscript](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004275) (Pozzorini et al. 2015). 

For questions or remarks, write to: christian.pozzorini@epfl.ch.