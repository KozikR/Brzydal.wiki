## Linux commands

### Editor

`vim.tiny`

### Use screen by ssh
    export DISPLAY=:0.0

### Turn screenserver off
    export DISPLAY=:0.0
    xset s off
    xset s noblank
    xset -dpms

### Compile OpenCV
CMakeLists.txt

    cmake_minimum_required(VERSION 2.8)
    project( DisplayImage )
    find_package( OpenCV REQUIRED )
    add_executable( DisplayImage DisplayImage.cpp )
    target_link_libraries( DisplayImage ${OpenCV_LIBS} )

Commands

    cmake .
    make