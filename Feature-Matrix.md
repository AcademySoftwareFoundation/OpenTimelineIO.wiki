Adapters may or may not support all of the features of OpenTimelineIO or the format they convert to/from. Here is a list of features and which adapters do/don't support those features.

Feature               | OTIO    | EDL            | FCPXML  | AAF     | RV
--------------------- | ------- | -------------- | ------- | ------- | --
Single Track of Clips | yes     | yes            | yes     | planned | write-only
Multiple Video Tracks | yes     | planned        | yes     | planned | write-only
Audio Tracks & Clips  | yes     | needs testing  | yes     | planned | ?
Filler                | yes     | needs testing  | yes     | planned | ?
Markers               | yes     | yes            | yes     | planned | planned
Nesting               | yes     | never          | yes     | planned | write-only
Transitions           | yes     | read-only      | planned | planned | write-only
Audio/Video Effects   | planned | needs research | planned | planned | planned
Speed Effects         | planned | planned        | planned | planned | planned
