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

If you're using Python3, you'll need to install opencv3.

**Note:** This will install a Python wrapper for the OpenCV library using your system's default Python interpreter. **If you want to run this library on a version of Python other than the default interpreter**, install an additional version of opencv-python, the Python wrapper, using a Python package installer for your preferred Python interpreter.

E.g. For a MacOS user whose default interpreter is Python2, but wants to run the library using Python3:

```
$ brew tap homebrew/science
$ brew info opencv3
$ brew install opencv3 # A Python2 wrapper for OpenCV3 is now installed
$ pip3 install opencv-python # Install the wrapper for Python3
```

# Command-line utilities

- ffmpeg (To install on MacOS with homebrew, type `brew install ffmpeg` in the command line.)