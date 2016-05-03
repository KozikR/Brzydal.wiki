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

### Hide cursor

    xsetroot -cursor emptycursor emptycursor

file emptycursor

    #define nn1_width 16
    #define nn1_height 16
    static unsigned char nn1_bits[] = {
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00};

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

## Sound

    pulseaudio --kill
    /usr/local/bin/xillinux-sound

    
    paplay ~/Brzydal/test.wav

Voic 
    espeak -v en "Hello my name is Bhshidall. I am social robot" --stdout|paplay


## OpenCV

### [Basics drawing](http://docs.opencv.org/2.4/doc/tutorials/core/basic_geometric_drawing/basic_geometric_drawing.html)