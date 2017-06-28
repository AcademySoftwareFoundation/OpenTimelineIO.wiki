# Overview

OpenTimelineIO Media Linkers are plugins that allow OTIO to replace MissingReferences with valid, site specific MediaReferences after an adapter reads a file.

The current MediaLinker can be specified as an argument to `otio.adapters.read_from_file` or via an environment variable.  If one is specified, then it will run after the adapter reads the contents of the file before it is returned back.

    #/usr/bin/env python
    import opentimelineio as otio
    mytimeline = otio.adapters.read_from_file("something.edl", media_linker_name="awesome_studios_media_linker")

After the EDL adapter reads something.edl, the media linker "awesome_studios_media_linker" will run and link the media in the file (if it can).


# Registering Your Media Linker
 
To create a new OTIO Adapter, you need to create a file mymedialinker.py. Then add a manifest that points at that python file:


        {
            "OTIO_SCHEMA" : "PluginManifest.1",
            "media_linkers" : [
                {
                    "OTIO_SCHEMA" : "MediaLinker.1",
                    "name" : "awesome_studios_media_linker",
                    "execution_scope" : "in process",
                    "filepath" : "mymedialinker.py"
                 }
            ],
            "adapters" : [
            ]
        }
          
Then you need to add this manifest to your `$OTIO_PLUGIN_MANIFEST_PATH` environment variable (which is ":" separated).

