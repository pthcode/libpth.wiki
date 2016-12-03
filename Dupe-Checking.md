* Artist name (reliable, baseline)
* Format (FLAC/MP3) + Bitrate is accurate
* File sizes
* Number of files
  * Number of log files (it's not a dupe if one has a log and the other does not)
* File naming
* Info hash
  * Problem with piece sizes `!= 18`
  * We can actually - if nothing else figures out with certainty whether it is a dupe or not - *download* the likely dupe candidate `.torrent` and just calculate its piece size.
* Medium (mostly reliable, especially if it's CD and has a `.cue`. But this can feasibly be wrong. We will receive more scrutiny if our tools don't detect those issues with the original upload)
* Album name (not necessarily reliable)
* Log score