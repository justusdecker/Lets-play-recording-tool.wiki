# FFMPEG

## Replacers
replacers are named like: __ `value` __

This keys will be replaced(in `ffmpeg_build`):

```json
{
    "__IN__" : video_path,
    "__OUT1__" : audio_mic_path,
    "__OUT2__" : audio_desk_path
}
```

## FFMPEG_DEFAULT

comes before the most commands
- Contains 'ffmpeg'
- This will be reduce terminal output
- Overwrites Files by default
- Has no replacers

## FFMPEG_CONVERT_AUDIO_TYPE

Converts Audio based on suffix like: 
`test.mp3` to `test.wav`

|key|type|desc|
|---|---|---|
|IN|`str`|Input Filepath|
|OUT|`str`|Output Filepath|

## FFMPEG_EXTRACT
An extremly fast ffmpeg command to extract 2 audio track from a video.
> [!NOTE]
> This Method is only ultra fast when you have the right audio type: `aac`, `mp3` etc.

|key|type|desc|
|---|---|---|
|IN|`str`|Input Filepath|
|OUT1|`str`|Output Filepath Mic|
|OUT2|`str`|Output Filepath Desktop|

## FFMPEG_AUDIO_COMBINE

Combine two audio tracks & apply volume changes

|key|type|desc|
|---|---|---|
|IN1|`str`|Input Filepath Mic|
|IN2|`str`|Input Filepath Desktop|
|VOLUME1|`float`|Volume for Mic|
|VOLUME2|`float`|Volume for Desktop|
|OUT|`str`|Output Filepath|

## FFMPEG_AUDIO_COMBINE_TRUNCATED

Combine two audio tracks & apply volume changes.
Cutted from `00:00:00` to `00:02:00`.

|key|type|desc|
|---|---|---|
|IN1|`str`|Input Filepath Mic|
|IN2|`str`|Input Filepath Desktop|
|VOLUME1|`float`|Volume for Mic|
|VOLUME2|`float`|Volume for Desktop|
|OUT|`str`|Output Filepath|

## FFMPEG_AUDIO_PF_LN_L

Uses:
- Highpass Filter : **13000**
- Lowpass Filter : **175**
- Loudness Normalization: **-15dB**
- Limiter : **0|0:1|1:0/-3|10/-3|20/-3:0.1:0:0:0** (Don't ask. I dont know what this means but it works)

to fix the Mic Audio Track

|key|type|desc|
|---|---|---|
|IN|`str`|Input Filepath|
|OUT|`str`|Output Filepath|

## FFMPEG_VIDEO_RENDER

A ultra fast command to combine: mic, desktop & video.

|key|type|desc|
|---|---|---|
|VIDEO|`str`|Input Filepath|
|AUDIO|`str`|Input Filepath combined audio|
|OUTPUT|`str`|Output Filepath|