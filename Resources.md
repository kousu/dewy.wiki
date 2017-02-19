# Getting IA Data
* [The Internet Archive API](https://archive.org/help/aboutsearch.htm)
* To download files from the trump archive:
    * [Install internetarchive package](https://internetarchive.readthedocs.io/en/latest/installation.html)
        * This gives you the ia command line tool
    * Create internet archive account
    * Run `ia configure` using account details
    * Using [this](https://gareth.halfacree.co.uk/2013/04/bulk-downloading-collections-from-archive-org) for additional reference, run `ia download --search='collection:trumparchive' --no-directories --glob=\*mp4`
    * Change glob argument as necessary


# Facial recognition with Python

There are two steps to identifying faces in images: facial _detection_, which finds bounding rectangles around faces and extracts the images in them, and facial _recognition_ which runs a classifier on that.

Here are some general libraries:

* [The OpenCV (Open Source Computer Vision) library](http://docs.opencv.org/2.4/modules/contrib/doc/facerec/facerec_tutorial.html)
* [libccv](http://libccv.org/)


* [Facial-Recognition](https://github.com/axelbellec/Facial-Recognition), a Python wrapper for OpenCV
    * The [same idea](https://github.com/shantnu/FaceDetect) with sketchier code but [a nice writeup](https://realpython.com/blog/python/face-recognition-with-python/)
    * The [same idea](http://liuliu.me/ccv/js/nss/) in javascript, for comparison; and look [even more](https://github.com/mtschirs/js-objectdetect#performance)

Recognition

* Scikit learn provides a [tutorial](http://scikit-learn.org/stable/auto_examples/applications/face_recognition.html) for facial recognition using eigenfaces and SVMs.
* [bob.bio packages](http://pythonhosted.org/bob.bio.base/index.html) provide functionality to run biometric recognition algorithms.

# Speech recognition with Python
* [SpeechRecognition] (https://github.com/Uberi/speech_recognition), a Python library for speech recognition. Link 
includes descriptions of several relevant speech recognition APIs.

# Automatic video tagging
* Scott Ge has consolidated [some research on automatic video tagging](http://scottge.net/2015/06/30/automatic-image-and-video-tagging/).

# Splitting video files
* [Thumbnail every x seconds](https://trac.ffmpeg.org/wiki/Create%20a%20thumbnail%20image%20every%20X%20seconds%20of%20the%20video)