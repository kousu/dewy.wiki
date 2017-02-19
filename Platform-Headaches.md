
Tips and tricks for working around your platform's broken package manager and whathaveyou.

# OS X

Install python with `brew install python` or `port install python27`; fighting with Apple's python distribution, which lacks even `pip`, is not worth it.

# FreeBSD

The FreeBSD sklearn is a version behind, of course, so you need to use the [0.17 reference and code](http://scikit-learn.org/0.17/)

The python `cv2` module is a pure(!) extension module ("site-packages/cv2.so") and for some godawful reason due to this `import cv2` glitches out on trying to access numpy; but loading numpy before cv2 tries fixes it, so you can just change all `import cv2`s to `import numpy, cv2`

`cv2.imshow` and the cv2 webcam interface don't work because the FreeBSD opencv package isn't built with GTK support. Recompiling by `cd /usr/ports/graphics/opencv2/ && doas make` and *making sure to choose the gtk features* didn't help; maybe `py27-opencv2` needs to be recompiled too?

---

