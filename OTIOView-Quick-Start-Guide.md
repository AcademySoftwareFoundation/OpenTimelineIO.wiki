# Overview

This wiki is for users who wish to get started using the "OTIOView" application to inspect the contents of editorial files.

# Install Prerequisites

OTIOView has an additional prerequisite to OTIO:

- PySide: https://wiki.qt.io/PySide_Downloads

You probably want the prebuilt binary for your platform.  PySide generally includes a link to the appropriate version of Qt as well.

# Get a Copy of the OpenTimelineIO Source

## From Binary

Download and unpack the latest version of OTIO from:

https://github.com/PixarAnimationStudios/OpenTimelineIO/releases

## From Source

In a shell, type:

    # cd to directory you want to be the parent of the OpenTimelineIO source directory
    git clone git@github.com:PixarAnimationStudios/OpenTimelineIO.git OpenTimelineIO

# Install OTIO

From the OpenTimelineIO directory, run:

    python setup.py install

## Configure Environment Variables for extra adapters

By default, when you install OTIO you will only get the "Core" adapters, which include CMX EDL, Final Cut Pro 7 XML, and the built in JSON format.  In order to get access to the "contrib" adapters (which includes the maya sequencer, rv and others) you'll need to set some environment variables.  If you need support for these formats, please consult the readme's section on ADAPTERS for details:

[README.md](https://github.com/PixarAnimationStudios/OpenTimelineIO/blob/master/README.md)

# Run OTIOView

From the OpenTimelineIO directory, you should now be able to run:

    bin/otioview.py -i path/to/your/file.edl
