# Linux/MacOS

1. Clone or download the source code. 

    `git clone --recursive http://github.com/mfranckie/aftershoq.git`

2. Set your path to contain the aftershoq and hilbertcurve directories:
    
    On MacOS and Linux, add the following line to ~/.bash_profile or ~/.profile:

    `export PYTHONPATH="path-to/aftershoq/:"path-to/aftershoq/hilbert_curve/:$PYTHONPATH"`

3. Install Jupyter to be able to run the tutorials:
           `pip install jupyter` 
or 
           `pip3 install jupyter`

4. Make sure your python installation includes numpy, scipy, and matplotlib.

5. If you run a separate simulation program, it may be convenient to also include it in your system path.

# Windows

To be updated