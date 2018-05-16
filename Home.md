OpenTimelineIO (OTIO) is an API and interchange format for editorial cut information. You can think of it as a modern Edit Decision List (EDL) that also includes an API for reading, writing, and manipulating editorial data.  It also includes a plugin system for translating to/from existing editorial formats as well as a plugin system for linking to proprietary media storage schemas.

OTIO supports clips, timing, tracks, transitions, markers, metadata, etc. but not embedded video or audio. Video and audio media are referenced externally. We encourage 3rd party vendors, animation studios and visual effects studios to work together as a community to provide adaptors for each video editing tool and pipeline.

## Links:
* [[OpenTimelineIO Home Page|http://opentimeline.io/]]
* [[OpenTimelineIO GitHub Project|https://github.com/PixarAnimationStudios/OpenTimelineIO]]
* [[OpenTimelineIO Discussion Group|https://groups.google.com/forum/#!forum/open-timeline-io]]

## Presentations:
* [OpenTimelineIO Siggraph 2017 Presentation Slides](files/OpenTimelineIO_2017_SIGGRAPH_Published.key.pdf)
* [OpenTimelineIO FMX April 2018 Presentation Slides](files/OpenTimelineIO_2018_04_26_FMX_Published.key.pdf)

## Documentation:
* [[Use Cases]]
* [[Architecture]]
* [[OTIO Timeline Structure]]
* [[OTIOView Quick Start Guide]]
* Writing Plugins
    * [[How to Write an OpenTimelineIO Adapter]]
    * [[How to Write an OpenTimelineIO Media Linker]]
* [[Feature Matrix]]
