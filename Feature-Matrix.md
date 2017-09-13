Adapters may or may not support all of the features of OpenTimelineIO or the format they convert to/from. Here is a list of features and which adapters do/don't support those features.

Feature                   | OTIO     | EDL            | FCPXML  | AAF     | RV         | ALE       |
------------------------- | -------- | -------------- | ------- | ------- | ---------- | --------- |
Single Track of Clips     | yes      | yes            | yes     | planned | write-only | yes       |
Multiple Video Tracks     | yes      | planned        | yes     | planned | write-only | flattened |
Audio Tracks & Clips      | yes      | needs testing  | yes     | planned | ?          | yes       |
Filler                    | yes      | needs testing  | yes     | planned | ?          | skipped   |
Markers                   | yes      | yes            | yes     | planned | planned    | no        |
Nesting                   | yes      | never          | yes     | planned | write-only | flattened |
Transitions               | yes      | read-only      | planned | planned | write-only | no        |
Audio/Video Effects       | planned  | needs research | planned | planned | planned    | no        |
Speed Effects             | planned  | planned        | planned | planned | planned    | no        |
Color Decision List (CDL) | metadata | yes            | planned | planned | planned    | planned   |
