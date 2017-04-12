
### SciTE-with-Python

A fork of the SciTE editor that adds Python scriptability

Also adds dozens of plugins and the following features: default keyboard bindings can be changed, menu items can be removed, current search term is shared between SciTE instances. 

### Linux

    # install prereqs
    sudo apt-get install libgtk2.0-dev
    sudo apt-get install python2.7-dev

    # build scintilla
    mkdir ~/scite-with-python
    cd ~/scite-with-python
    git clone https://github.com/downpoured/scite-with-python.git
    cd scite-with-python/src/scite/scintilla/gtk
    make
    
    # build scite
    cd ../../scite/gtk
    make
    sudo make install

    # run scite
    SciTE_with_python

### Windows

go to the [Python downloads page](https://www.python.org/downloads/windows/)

look for `Python 2.7`, and then run the `Windows x86 MSI installer`

download [scite_with_python_0_7_0_win32.zip](https://github.com/downpoured/scite-with-python/releases/download/v0.7.0/scite_with_python_0_7_0_win32.zip) and uncompress

open `SciTE.exe`


