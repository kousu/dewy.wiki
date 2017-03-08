
We have a few different ideas for approaches to creating useful metadata from video files.

The end goal is to be able to run
```
$ dewy video.mp4
```
and have metadata about video.mp4 extracted ((to a subfolder? to a specified output file? to json??)).

## Face Tagger

The face tagger reads video files and outputs names attached to intervals of time in the video, representing the regions where each distinct person was seen.

Because our target video content is open ended, we plan to use a semi-supervised approach: we have a training set of known faces with known names that we use to teach our model to try to recognize faces extracted from the input. Recognized faces get tagged, and anyone unrecognized (as measured by our classifier's internal confidence metric) gets output to a supervisor user, who then manually adds them to the training set with a tag.

The detailed spec for how to go about this follows.

### Face Tagger Data Flow

The master face tagger script is run like
```
faces vid.ext
```
and outputs who is in each region of the video:

```
[00:13 - 01:22] Albert
[00:23 - 00:54] Frank
[01:25 - 03:36] Nyogma
[03:43 - 07:23] Ho Chin
```

plus as a side effect, the unrecognized faces as cropped and saved
```
vid/unrecognized/frame$FRAME_face$ID.png
```

To do this, it uses a data pipeline like this:

```
vid.mp4 | frames |* faces | tag --training_set training_folder/ | ({ recognized name as text, unrecognized face as image }, timestamp) *|* (interval, name)
```

(note: |* means a fan-out to a list of subitems, *| means an aggregation).

As a by-product this pipeline produces a folder of unrecognized faces in `unclassified/`; the user should then go and hand-classify this. In theory, over time, the number of unrecognized faces should drop as more training data is constructed.

### Potential revision pathway

v0

```
vid_extract_faces vid.mp4
```

- ffmpeg -> frames/ folder
- loop:
   - frames/ -> faces/


v1

```
tag_faces -t labelled/ vid.mp4
```

- ffmpeg -> frames/ folder
- loop:
   - frames -> faces
   - faces -> train the facial recognizer -> labels, or bin them unrecognized

v2

```
tag_faces -t labelled/ vid.mp4
```

 - train facial recognizer, store in RAM
 - loop:
    - opencv -> frames (*inlining with opencv avoids incurring disk I/O slowness from writing and reading frames which we're just going to delete*)
    - frames -> faces (again, in memory)
    - faces -> labels, or bin them unrecognized

Note: the one advantage of using ffmpeg: it has an easily tunable dropout rate with `fps=`, which can speed up the process immensely. Of course, we can replicate this in python just by adding `continue`s.

v3

Parallelize.

v4

Eventually training the facial recognizer for each video will get too slow, so at that point:

1. `facial_train labelled/` -> model.bin
2. `tag_faces -m model.bin vid.mp4`
  - same as before, but instead of training the model, it's loaded from disk

`facial_train` can be run from cron(8) or after a batch of users come through and provide training labels.

v5

For the recognized faces, reduce lists of timestamps to lists of intervals.

v6

Apply some unsupervised facial recognition in order to helpfully bucket the unrecognized folder futher into subfolders; but the user can still manually override its decisions just by moving the output faces somewhere.

### Validation

As we work we need to sanity check our work.

One way to do this is to write unit tests, though this is tricky to do with machine learning because all the numbers change all the time and it's a wild and crazy ride through a funhouse of clowns.

The other sanity check is to do some sort of statistical validation?!

An important thing to check is bias built in by the structure of our data or algorithm; is our facial recognition [racist](http://boingboing.net/2016/02/05/big-data-ethics-racially-bias.html)? There's a [paper](https://arxiv.org/abs/1610.02413) which provides just such a test.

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

## Interface

The long term goal is that videos should become hyperlinked by their metadata, much like [OpenParliament](https://openparliament.ca/search/?q=%22rights+and+freedoms%22) or [GovTrack](https://www.govtrack.us/congress/votes) do for legislation and the legislative process. Character co-occurence can be mapped. A webapp is probably the simplest and most accessible way to provide this. For reference, the [Internet Archive](http://archive.org/details/trumparchive) has already built a useful beginning, but it's worth prototyping our own design.

In addition to cross-referencing, there should be an interface that crowd-sources labels for the unrecognized faces.

If/when we deploy publicly we need to think much harder about compartmentalization and security.

Once we have something useful, we should reach out to the Internet Archive and see if they would like to integrate our work.