
## Workflow (Production)

### Record

**Completely automated**

Select Option 1 in the Main Menu

Thats it! You only need to start the recording in OBS.

If you want to quit the recording menu: `STRG + C` in terminal.

> [!CAUTION]
> `STRG + C` or closing the terminal while you recording can lead to data loss!

To record you need connection to the OBS Webserver!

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
6. Export all tracks in batch
7. Answer the lprt filedialog

### Audio Compare

Audio comparing is mostly automated. 
You only need to: 
- start audio compare
- change audio volume


### Render

**Completely automated**

#### First Recording

1. Open LPRT & `obs`
2. In LPRT select option `1`
3. Start Recording in `obs`
4. You see your recording time & LPRT will create a new entry in the selected episode

