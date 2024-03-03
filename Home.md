Welcome to the 42_so_long wiki!

# Link Collection

Follow the instructions here (wsl2):  
https://harm-smits.github.io/42docs/libs/minilibx/getting_started.html#compilation-on-linux  
https://github.com/42Paris/minilibx-linux  
`sudo apt-get update && sudo apt-get install xorg libxext-dev zlib1g-dev`  

In addition the Firewall settings need to be adjusted on some systems (Windows Defender Firewall -> Advanced settings -> Inbound Rules -> Xming Public enabled allow (from enabled deny)  
https://github.com/microsoft/WSL/issues/6181  

`export DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk'{print $2}'):0.0`  

Aus <https://harm-smits.github.io/42docs/libs/minilibx/getting_started.html#compilation-on-linux>  

X11-apps for xeyes  

https://qst0.github.io/ft_libgfx/  

## Xlib Manual
https://www.x.org/releases/current/doc/libX11/libX11/libX11.pdf

## Xlib Documentation
https://www.x.org/wiki/ProgrammingDocumentation/

## Xlib Book
https://books.google.de/books?id=d8tByjvMmIwC&pg=PA276&lpg=PA276&dq=StructureNotifyMask&source=bl&ots=mqSIdo10L7&sig=ACfU3U1JoRK0GimWJET6qfg9Np2anmQLaA&hl=de&sa=X&ved=2ahUKEwj9zqbA_IH0AhXP0qQKHUNjAj4Q6AF6BAgCEAM#v=onepage&q=StructureNotifyMask&f=false

## Pixel Manipulation (Redrawing, Resizing etc) Baics
https://github.com/keuhdall/images_example

## Dynamically allocated 2D array
https://www.geeksforgeeks.org/dynamically-allocate-2d-array-c/  

https://www.knowprogram.com/c-programming/2d-array-of-strings-in-c/


## Mlx_destroy_display Workaround (linux vs mac)
https://42born2code.slack.com/archives/CMX2R5JSW/p1619706642324600?thread_ts=1619633017.307900&cid=CMX2R5JSW

## Reachable memory leaks
https://stackoverflow.com/questions/3840582/still-reachable-leak-detected-by-valgrind/3857638

 

