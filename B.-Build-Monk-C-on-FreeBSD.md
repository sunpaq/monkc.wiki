because i need the wildcard function of GNU make
to auto compile all the .c files under ./build folder

#### FreeBSD users need to:
**#pkg install gmake**

#### then:
cd src
**#gmake install**
(or use sudo)

#### build your project:
0. mkdir myproject && cd myproject
1. mcbuild -create
2. write code under src folder
3. mcbuild -sync
4. cd build && gmake
