If you are interested in tophat, but don't know, where to get started, this might be useful to you.

## Getting tophat

To download and install tophat, follow these instructions.

#### windows

Download the windows zip from releases. Extract it and run the `install.bat` file. Then make a shortcut for `tophat-gui.exe`. That will be your main way of running games.

#### linux

Download the linux cli tool and add it to the path (recommended). Then run:
1. `tophat get`
2. `tophat install tophat.zip`

## Making new project

Although you can make projects by hand, it is much simpler to use the tool. This will initialize it with hello world preset.

#### linux

Navigate to the directory, where you want to have your project and use `tophat init`.

#### windows

Use the `open workspace` option to choose a new folder. The use the `init` option.

## Running project

When you have the game set up, you can run the project.

#### linux

Use `tophat run` in the directory, your project is in.

#### windows

With workspace opened, use the run option. If you don't see it, that means, your workspace is not valid.

...

Congrats! You have achieved hello world. Now you can browse the [examples](https://github.com/marekmaskarinec/tophat/tree/main/examples), or read more [docs](https://github.com/marekmaskarinec/tophat/wiki/Umka-libraries).