# Linux/MacOS

1. Clone the source code using git:

   `git clone --recursive http://github.com/mfranckie/aftershoq.git`

   Alternatively, download it from:

   `http://github.com/mfranckie/aftershoq.git`

2. Set your path to contain the aftershoq and hilbertcurve directories:
    
    On MacOS and Linux, add the following line to ~/.bash_profile or ~/.profile:

    `export PYTHONPATH="path-to/aftershoq/:"path-to/aftershoq/hilbert_curve/:$PYTHONPATH"`

3. Install Jupyter to be able to run the tutorials:
     
   `python -m pip install jupyter` 

   or 

   `python3 -m pip install jupyter`

Pip should come with most python distributions. However, if you do not have pip installed, it is strongly recommended that you install it.

4. Make sure your python installation includes numpy, scipy, matplotlib, and lxml.
These can be easily installed with pip (or pip3):

           python -m pip install numpy
           python -m pip install scipy
           python -m pip install matplotlib
           python -m pip install lxml


5. If you run a separate simulation program, it may be convenient to also include it in your system path.

# Windows

To be updated