_Command-line utilities are designed for Unix-based systems. This is alpha code so if you find yourself fighting with this step please submit fixes._

_For MacOS users, homebrew is a helpful package manager that you can install [here](https://brew.sh)._

# Python dependencies

Install Python dependencies with `pip install -r requirements.txt`.

## [OpenCV](http://opencv.org)

OpenCV is an open source computer vision library with a well-developed Python interface. Links to install OpenCV for many platforms are [here](http://opencv.org/downloads.html).

On MacOS, you can install OpenCV using homebrew (kudos to [jjyap's helpful wordpress post](https://jjyap.wordpress.com/2014/05/24/installing-opencv-2-4-9-on-mac-osx-with-python-support/)):
```
$ brew tap homebrew/science
$ brew info opencv
$ brew install opencv
```

# Command-line utilities

- ffmpeg (To install on MacOS with homebrew, type `brew install ffmpeg` in the command line.)