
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

To do this, it uses a data pipeline like this:

```
vid.mp4 | frames |* faces | tag --training_set training_folder/ | ({ recognized name as text, unrecognized face as image }, timestamp) *|* (interval, name)
```

(note: |* means a fan-out to a list of subitems, *| means an aggregation).

As a by-product this pipeline produces a folder of unrecognized faces in `unclassified/`; the user should then go and hand-classify this. In theory, over time, the number of unrecognized faces should drop as more training data is constructed.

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

## UI

The long term goal is that videos should become hyperlinked with their metadata, much like [OpenParliament](https://openparliament.ca/search/?q=%22rights+and+freedoms%22) or [GovTrack](https://www.govtrack.us/congress/votes). A webapp is probably the simplest and most accessible way to do this. For reference, the [Internet Archive](http://archive.org/details/trumparchive) has already built a useful beginning to this. At that point, we need to think much harder about compartmentalization and security.

As an additional UI feature, there should be a page for crowd-sourcing tags for unrecognized faces.

Once we have something useful, we should reach out to the Internet Archive and see if they would like to integrate our work.