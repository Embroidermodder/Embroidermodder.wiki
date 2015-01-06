These are instructions for compling on GNU/Linux:

Start in the directory `home/your_user_name/`

`mkdir "from github"`

`cd "from github"`

`git clone https://github.com/Embroidermodder/Embroidermodder.git`

`cd Embroidermodder/embroidermodder2`

`qmake`

`make`

`./embroidermodder2`

Note: The directory name "from github" can be whatever directory name you choose. It's not important to the project, only for you to keep track of source code directory.

Note: Typing the quotation marks in "from github" allows you to use spaces in a file or directory name in terminal, and if not using spaces in the name they are not necessary.


1) A little info on qmake: qmake generates the Makefiles, that is it's primary purpose. You shouldn't be modifying Makefiles themselves because every time you run qmake, it will wipe out any changes you have made. qmake is like CMake, scons, autotools, etc... in that respect. You can look into the Makefiles to determine where the problem is occuring but once you have found an issue, the changes need to be made to the .pro files.

2) All of the projects in the Embroidermodder repository use qmake as the default build system. As per the readme, simply typing qmake && make will just work as long as you run it from the proper directory. Admittedly, there is not a .pro file in the top level directory, but if there was, it would simply run qmake on the .pro file in the project-files/qmake directory, which in turn will run qmake on all the other sub-projects.

3) All of the sub-projects can be built individually and do not rely on one another. Assuming you start in the top level Embroidermodder directory:

To build only embroidermodder2 and then run the resulting binary:

`cd embroidermodder2`

`qmake`

`make`

`./embroidermodder2`

To build only libembroidery-convert and then run the resulting binary:

`cd libembroidery-convert`

`qmake`

`make`

`./libembroidery-convert`

To build the KDE4 thumbnailer and then install it(because it can't be run individually without the Dolphin file manager):

`cd thumbnailer-kde4`

`qmake`

`make`

`sudo make install`

To build everything (as the readme mentions) and then use the convenience shell scripts to run libembroidery-convert and embroidermodder2:

`cd project-files/qmake`

`qmake`

`make`

`./libembroidery-convert`

`./embroidermodder2`

Note that aside from the KDE4 thumbnailer, that you do not need to do a sudo make install unless you plan on permanently installing it into the /usr directory where you can then run them thru the terminal without having to specify the absolute path (This is standard unix behavior, you probably know this but I'm mentioning it here in case others may be new to it).

4) Dependencies explained:

a. libembroidery-convert are written in pure C and uses libembroidery to handle the formats. Even though we use qmake to build it, it does not rely on Qt at all.

b. embroidermodder2 is written in C++ using Qt and uses libembroidery to handle formats.

c. the KDE4 thumbnailer is written in C++ and uses Qt, KDE and libembroidery.

A special note about libembroidery. Since we created it and it is not considered a third party library to us, we just tell qmake to include the files in each separate project. This is effectively the same as static linking but we are not building the library standalone. It is possible to build a static or shared standalone version of libembroidery but there are separate instructions in that folder specifically for that purpose. Until there is an official shared-lib (.so) release of libembroidery and we feel it should be included in the upstream distro repos, it's best to just build stuff the way I have described above. (Anyone running a PPA or Sid can likely disregard this because they already know they are playing with fire anyway hehe :)

5) embroidermodder2 can be built using Qt4 or Qt5. It will work with either. If you have both installed on your system, you can use the package/app qtchooser to switch between the two depending on whether you have the package qt4-default or qt5-default installed.

6) The KDE development libs are optional.