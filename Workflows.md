
# Workflow (Production)

## Record
Select the desired lets play

Press **"connect"**

Start recording in OBS.

> [!INFORMATION]
> **Common Issues**
>
> Is OBS open? - If not open OBS!
> 
> Did you opened the OBS webserver correctly? - If not [read this](Setup.md#connecting-lprt-to-obs)
>
> Did you set the OBS Settings in LPRT: IP, Port & Password? - If not [read this](Setup.md#connecting-lprt-to-obs)

> [!NOTE]
> 
> Experiencing other issues? - [Troubleshooting Page](Throubleshooting.md) 

## Thumbnail Generation

Select the desired lets play & episode range.

press **run**

> [!NOTE]
>
> Make sure you have created the [Thumbnail Automation Data](thumbnail_automation_data.md)
> 
> Having any trouble? You find here the [Troubleshooting Page](Throubleshooting.md) 

## Audio Fetch

Select the desired lets play & episode range.

press **run**

> [!NOTE]
>
> Make sure the video you want to extract from exists!

## Audio Fix

Select the desired lets play & episode range.

press **run**

> [!NOTE]
>
> Make sure the audio you want to fix exists!

## Send to Audacity

Select the desired lets play & episode range.

press **run**

> [!INFORMATION]
> **Common Issues**
>
> Is Audacity open? - If not open Audacity!
>
> Is the mod-pipe enabled? - If not [read this](Setup.md#connecting-to-audacity)

> [!NOTE]
>
> Make sure the audio you want to send exists!

## Compare & Render

## Set Title

Select the desired lets play & episode range.

Set title or take screenshots while preview your video

## Deploy

Select the desired lets play & episode range.



**Completely automated**

Select the desired lets play

Press **"connect"**

Thats it! You only need to start the recording in OBS.

You find common problems & solutions [here]()

### Thumbnail Generation

**Completely automated**

> [!NOTE]
> Sometimes you need to rerender a thumbnail. (Wrong Frame etc.)
> Thats the only thing you need to do. 

### Audio Fetch

**Completely automated**

### Audio Fix

**Completely automated**

Audio Fix does:
1. Lowpass
2. Highpass
3. Loudness Normalization
4. Limiter

### Audacity

1. Import
2. Get Noise Profile
3. Select Track
4. Noise Reduction
5. Do this until all Audios are done
6. Export all tracks in batch ![Settings](img/audacity%20export%20settings.PNG)
7. Answer the lprt filedialog

### Audio Compare

Audio comparing is mostly automated. 
You only need to: 
- start audio compare
- change audio volume

### Render

**Completely automated**



