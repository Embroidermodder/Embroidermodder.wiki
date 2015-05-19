#Tested on Mac OS X 10.10.4 with [Homebrew](http://brew.sh) already installed:
###From the Terminal:

     brew install libpng
     brew install python3
     brew install --with-python3 boost-python
     brew install qt5

     cd /Applications
     git clone https://github.com/Embroidermodder/Embroidermodder.git
     
     cd Embroidermodder/project-files/qmake
     /usr/local/Cellar/qt5/5.4.*/bin/qmake ../everything.pro
     make -j8

     open /Applications/Embroidermodder/embroidermodder2/embroidermodder2.app/