# bin.automations_new.py

This Module does generate on start all essential paths & contains all automations e.g. FetchAudioWF


Contains:
- GenericWorkFlow
- ThumbnailGenerator
- FetchAudio
- FixAudio
- Send2Audacity
- CompAndRender
## AudioPlayer

A Tkinter Toplevel window that functions as a simple audio player.

This player allows users to play, stop, and navigate through a list of audio
files. It also provides a volume control and displays the current episode
number. The audio playback functionality relies on external functions
`stop_audio`, `ffmpeg_run`, and `play_audio`.

### stop
Stops the currently playing audio and updates button states.