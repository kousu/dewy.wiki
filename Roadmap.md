
We have a few different ideas for approaches to creating useful metadata from video files.

The end goal is to be able to run
```
$ dewy video.mp4
```
and have metadata about video.mp4 extracted ((to a subfolder? to a specified output file? to json??)).

## Face Tagger

The face tagger reads video files and outputs names attached to intervals of the.

Because our target video content is open ended, we plan to use a semi-supervised approach: we have a training set of known faces with known names that we use to teach our model to try to recognize faces extracted from the input. Recognized faces get tagged, and anyone unrecognized (as measured by our classifier's internal confidence metric) gets output to a supervisor user, who then manually adds them to the training set with a tag.

The detailed spec for how to go about this follows.

### Face Tagger Data Flow

The master face tagger script is run like
```
dewy_faces vid
```
and outputs (...)

To do this, it uses these subprograms:

```
faces vid.mp4 | frames |* faces | tag --training | { recognized name as text, unrecognized face as image } | 
```

To train the face recognize


### Validation

As we work we need to sanity check our work.

One way to do this is to write unit tests, though this is tricky to do with machine learning because all the numbers change all the time and it's a wild and crazy ride through a funhouse of clowns.

The other sanity check is to do some sort of statistical validation?!

## Voice Tagger

The voice tagger is similar to the face tagger, but it recognizes voiceprints instead.

## Subtitler

Generates subtitles from video using speech to text algorithms.

## Subtitle Processing

A lot of videos come with subtitles already in text; or if not, the subtitler might be able to produce them.

Given these text files, there are some directions we can go:

* Research project: Archive.org's [TV archive](https://archive.org/details/tv?time=2017&q=New%20York) puts topic frequency tags [on each video](https://archive.org/details/KGO_20170117_120000_America_This_Morning/start/939/end/999). What are these? n-grams? And what are the details? They have some strange behaviour, like listing "New York" when not "New" nor "York".
* Improve the n-gram modeller.
* Apply [LDA](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation) or other [topic modelling](https://www.cs.princeton.edu/~blei/topicmodeling.html) algorithms approaches.