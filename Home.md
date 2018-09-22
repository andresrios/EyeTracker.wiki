# Welcome to the EyeTracker wiki!

Lets get started.

## What do you need?
I order to run the calibration logic you will need the [Calibration_logic_v0.3.py](https://github.com/andresrios/EyeTracker/blob/master/Calibration_logic_v0.3.py) file which runs with [Python 2.7](https://www.python.org/downloads/release/python-2715/) and the folder [img] (https://github.com/andresrios/EyeTracker/tree/master/img) which contains the some images files that you'll see on the menu.

You'll need three libraries: `import pygame`, `import time`,`import random`.

You can get Pygame [here](https://www.pygame.org/download.shtml). 
The script is working with v1.9.1: [pygame-1.9.1.win32-py2.7.msi 3.1MB](http://pygame.org/ftp/pygame-1.9.1.win32-py2.7.msi)

## Resolution stuff

Right now the calibration page shows the FULLSCREEN handle by this line: 

`gameDisplay = pygame.display.set_mode((0, 0), pygame.FULLSCREEN)`, 

however you can control your screen resolution through this lines: 

`display_width = (infoObject.current_w /1)`

`display_height = (infoObject.current_h /1)`

`##gameDisplay = pygame.display.set_mode((display_width, display_height))`


### Example: 
You don't want the FULLSCREEN for calibration page, you only want the half of the resolution of the screen. Your code shall be:   

`display_width = (infoObject.current_w /2)`

`display_height = (infoObject.current_h /2)`

`gameDisplay = pygame.display.set_mode((display_width, display_height))`

`##gameDisplay = pygame.display.set_mode((0, 0), pygame.FULLSCREEN)` (commented).

## Number of calibration points

The applications supports "n" number of cal points if "n" is multiple of 4 (e.g. 4,8,12,16...).
You can change it on this line: 

`number_of_points = 8 ##get from main`  

## Coordinates and percentage of the calibration points

when `show_cal_circles()` function is called, some "n" random calibration points start to show on the screen. 

On the console you´ll get the coordinates (x, y) and the percentage relative to the width and height of the screen:

`Screen resolution: x:1920, y:1080`

`Coordinates for point 1: x:703, y:219 ||Screen Percentage: x:36.61, y:20.28`

`Coordinates for point 2: x:1059, y:365 ||Screen Percentage: x:55.16, y:33.80`

`Coordinates for point 3: x:179, y:799 ||Screen Percentage: x:9.32, y:73.98`

`Coordinates for point 4: x:1874, y:699 ||Screen Percentage: x:97.60, y:64.72`

`Coordinates for point 5: x:703, y:219 ||Screen Percentage: x:36.61, y:20.28`

`Coordinates for point 6: x:1059, y:365 ||Screen Percentage: x:55.16, y:33.80`

`Coordinates for point 7: x:179, y:799 ||Screen Percentage: x:9.32, y:73.98`

`Coordinates for point 8: x:1874, y:699 ||Screen Percentage: x:97.60, y:64.72`

`done`


