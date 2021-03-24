This is the main library. It is mainly used for the setup function and cycle function, both needed for running the game.

# exported functions

## fn sleep
`fn sleep*(t: int)`

Sleeps `t` number of milliseconds.

## fn setup
`fn setup*(title: str, w, h: int32)`

Opens a window with specified title and setups drawing.

## fn setwindowtitle
`fn setwindowtitle*(title: str)`

Sets title of the window to a given string.

## fn cycle
`fn cycle*(w, h: ^int, bgcolor: uint32, cam: rectangle.rect)`

Function, that performs rendering and updates scaling. It should always be run as the first function of the game loop. First two arguments are pointers to int32. These will be updated with width and height of the screen. Second is color which will be used as the game's background. Last one is you camera.

# other functions (unexported)

## fn debug and fn debug2
Those are for me to test stuff. Do not use them.

## fn visualizecam
`fn visualizecam(w, h: int32, color: uint32)`

This draws a rectangle to visualize camera.

## fn updatescaling
`fn updatescaling(w, h, camw, camh: int)`

Function, that calculates game's scaling.

# exported variables

## delta
This variable holds delta of last frame in ms.

# other variables
## start
This variable holds the clock time, when current frame started
## end
This doesn't even need to exist
