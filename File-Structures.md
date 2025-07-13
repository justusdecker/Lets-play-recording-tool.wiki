# File Structures

> [!CAUTION]
> Some file structures will change in development.
> Keep yourself up to date!

## Episodes

|id|key|type|
|---|---|---|
|0|video_path|`str`|
|1|audio_mic_path|`str`|
|2|audio_desktop_path|`str`|
|3|thumbnail_path|`str`|
|4|thumbnail_frame|`float`|
|5|has_problem|`bool`|
|6|audio_mic_edit1_path|`str`|
|7|audio_mic_edit2_path|`str`|
|8|audio_desktop_edit1_path|`str`|
|9|audio_desktop_edit2_path|`str`|
|10|title|`str`|
|11|episode_number|`int`|
|12|upload_at|`int`|
|13|final_video|`str`|

## Lets Play

|id|key|type|
|---|---|---|
|0|version|`str`|
|1|episode_path|`str`|
|2|tad_path|`str`|
|3|name|`str`|
|4|game_name|`str`|
|5|episode_length|`int`|
|6|description_path|`str`|


## Thumbnail Automation Data

```json
[
    {
        "pos": [0,0]
    },
    {
        "path": "test_logo.png",
        "scale": 1,
        "rot": 45,
        "pos": [100,100]
    },
    {
        "path": "",
        "scale": 2,
        "rot": -45,
        "color": [255,255,255,255],
        "ol_color": [1,1,1,255],
        "size": 40,
        "pos": [100,100]
    }
]
```

### Background
The background is the first index currently you can define only the `fixed` Background position.
> [!NOTE]
> In the future there will be more options!
> Something like random position, rotation etc.
### Logo
The logo is the second index. You can define:
|key|val|
|---|---|
|path|`str`|
|scale|`float` or `int`|
|rot|`float` or `int`|
|pos| `tuple` or `list` cont. `int`|
### Text
The text is the third index. You can define:
|key|val|
|---|---|
|path|`str`|
|scale|`float` or `int`|
|rot|`float` or `int`|
|pos| `tuple` or `list` cont. `int`|
|color|`tuple` or `list` cont. **4** `int`|
|ol_color|`tuple` or `list` cont. **4** `int`|
|size|`int`|