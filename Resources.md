# Getting IA Data
* [The Internet Archive API](https://archive.org/help/aboutsearch.htm)
* To download files from the trump archive:
    * [Install internetarchive package](https://internetarchive.readthedocs.io/en/latest/installation.html)
        * This gives you the ia command line tool
    * Create internet archive account
    * Run `ia configure` using account details
    * Using [this](https://gareth.halfacree.co.uk/2013/04/bulk-downloading-collections-from-archive-org) for additional reference, run `ia download --search='collection:trumparchive' --no-directories --glob=\*mp4`
    * Change glob argument as necessary


# Image processing

* [The OpenCV (Open Source Computer Vision) library](http://docs.opencv.org/2.4/modules/contrib/doc/facerec/facerec_tutorial.html)
* [libccv](http://libccv.org/)


# Facial recognition with Python

There are two steps to identifying faces in images: facial _detection_, which finds bounding rectangles around faces and extracts the images in them, and facial _recognition_ which runs a classifier on that.

### Detection

* [Facial-Recognition](https://github.com/axelbellec/Facial-Recognition), labels faces using the Python wrapper for OpenCV
    * The [same idea](https://github.com/shantnu/FaceDetect) with sketchier code but [a nice writeup](https://realpython.com/blog/python/face-recognition-with-python/)
    * The [same idea](http://liuliu.me/ccv/js/nss/) in javascript, for comparison; and look [even more](https://github.com/mtschirs/js-objectdetect#performance)

### Recognition

* Scikit learn provides a [tutorial](http://scikit-learn.org/stable/auto_examples/applications/face_recognition.html) for facial recognition using eigenfaces and SVMs.
* [bob.bio packages](http://pythonhosted.org/bob.bio.base/index.html) provide functionality to run biometric recognition algorithms.

## Unsupervised Facial Recognition

Supervised facial recognition -- when we have a corpus of faces tagged with names -- allows us to automatically tag videos given persons of interest, but it doesn't allow us to deal with the problem the Internet Archive has, which is to massage a giant corpus of only partially-tagged videos into sense. We need to be able to detect faces and recognize them as the same continuous face, without previously knowing who they are.

It looks like this is an active research area, but it seems to be far enough along to be usable:

* [T. Cour, B. Sapp, C. Jordan, B. Taskar. Learning from ambiguously labeled images. IEEE Conference on Computer Vision and Pattern Recognition. 2009.](https://doi.org/10.1109/cvprw.2009.5206667) ([demo](https://www.youtube.com/watch?v=UWrjiF4Uyzg))
* [T. Barbu, “Unsupervised SIFT-based Face Recognition Using an Automatic Hierarchical Agglomerative Clustering Solution,” Procedia Computer Science, vol. 22, pp. 385–394, 2013.](https://www.researchgate.net/profile/Tudor_Barbu/publication/236417612_Unsupervised_SIFT-based_Face_Recognition_Using_an_Automatic_Hierarchical_Agglomerative_Clustering_Solution/links/55f3ef1e08ae1d980394b433.pdf)
* [B. Raytchev and H. Murase, “Unsupervised face recognition by associative chaining,” Pattern Recognition, vol. 36, no. 1, pp. 245–257, Jan. 2003.](https://doi.org/10.1016/s0031-3203(02)00068-7)

# Speech recognition with Python
* [SpeechRecognition] (https://github.com/Uberi/speech_recognition), a Python library for speech recognition. Link 
includes descriptions of several relevant speech recognition APIs.

# Automatic video tagging
* Scott Ge has consolidated [some research on automatic video tagging](http://scottge.net/2015/06/30/automatic-image-and-video-tagging/).

# Splitting video files
* [Thumbnail every x seconds](https://trac.ffmpeg.org/wiki/Create%20a%20thumbnail%20image%20every%20X%20seconds%20of%20the%20video): `ffmpeg -i myvideo.avi -vf fps=1/60 img%03d.jpg`

# Related Works
* [Make America Kittens Again](https://chrome.google.com/webstore/detail/make-america-kittens-agai/klchnmggepghlcolikgaekpibclpmgcm)