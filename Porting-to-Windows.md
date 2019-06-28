1. Install [MSYS2](https://www.msys2.org/)
2. Launch MSYS2 MinGW64 launcher in admin mode.
3. Use `pacman` to install the followings:
  - mingw64/mingw-w64-x86_64-python3-numpy
  - mingw64/mingw-w64-x86_64-cmake
  - mingw64/mingw-w64-x86_64-boost, or mingw64/mingw-w64-x86_64-gsl 
  - git 

4. Build
    - git clone https://github.com/BhallaLab/moose-core 
    - cd moose-core 
    - cmake -G"MSYS Makefiles" -DWITH_BOOST=ON -DPYTHON_EXECUTABLE=C:/msys64/mingw64/bin/python3
 ..
    - make 


