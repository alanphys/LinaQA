
.. index::
   pair: Installing; Windows

Installing a new version under Windows
--------------------------------------

From version 0.9 the Windows version of LinaQA is available as a one-file executable. The latest release can be downloaded from the `Github repository <https://github.com/alanphys/LinaQA/releases>`_. Copy the LinaQA-0.X.xxx.exe file into an appropriate directory where X.xxx is the version number.

LinaQA can still be installed in a Mini/Anaconda/python environment from Github using:

``git clone --recurse-submodules https://github.com/alanphys/LinaQA.git``

If already cloned use:

``git submodule update --init --recursive``

To install dependencies and make editable do:

``pip install -e .``

from the install directory.

