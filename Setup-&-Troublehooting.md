> [!IMPORTANT]
> All of the programs are needed to make LPRT fully function!

# Setup
## Connecting LPRT to OBS
1. Installation
   - Download & Install OBS like you do it with any other program. Get it from the [OBS Website](https://obsproject.com/de) or use the [Steam version](https://store.steampowered.com/app/1905180/OBS_Studio/)
2. Enable the OBS Webserver
   - Open OBS
   - Click on the `tools` dropdown
   - Click on `Websocket Server-Settings`
   - Activate `Websocket Server`
   - Activate `authentification`!
   - Generate a new password
   - Click on show `Connection information`
   - Update the OBS Settings in LPRT
   - You can change the settings manually by copy the `ip`, `port` & `password` into `{ROOT}/obs_settings.json`.
        ```json
        {
            "ip": "{your ip}",
            "port": "{your port}",
            "pw": "{your password}",
            "timeout": 1
        }
        ```
3. First Recording
    - Open LPRT & OBS
    - Go to the recording page(Did created a lets play? No then you need todo this first! )
    - Start Recording in OBS
    - You see your recording time & LPRT will create data for further automation

## Connecting to Audacity

1. Installation - Audacity itself
   - Download & Install Audacity like you do it with any other program. (You need to remember the audacity filepath!)
   - Get the 3.0.0 Audacity version from [here](https://www.fosshub.com/Audacity-old.html)
   -    > [!WARNING]
        > Currently only Audacity 3.0.0 is supported.
        > 
        > Other versions might not work as expected!
2. First startup
    - On the first startup you need to enable the modpipe.
    - !["like-this"](img/audacity%20to%20settings.PNG)
    - Go to Edit > Settings
    - !["like-this"](img/audacity%20settings%20to%20modules.PNG)
    - Go to Module & enable mod-script-pipe
    - Restart Audacity for the next step
3. Installation - FFMPEG for Audacity
    - Download the 2.2.2 version from [here](https://lame.buanzo.org/)
    -   > [!WARNING]
        > Currently only FFMPEG-Audacity 2.2.2 is supported.
    - Go to Edit > Settings
    - !["like-this"](img/audacity%20to%20settings.PNG)
    - Goto Libraries > search
    - !["like-this"](img/audacity%20ffmpeg.PNG)
    - A filedialog open up.
    - Select the `avformat-55.dll` normally located in `C:\Program Files\FFmpeg For Audacity\`. (Only if Audacity does this not automatically)
    - Restart Audacity

## FFMPEG Installation

1. Download the `ffmpeg` `zip` file from [this website](https://www.gyan.dev/ffmpeg/builds/).
2. Copy `ffmpeg`, `ffplay`, `ffprobe`(currently not needed!) into the `lprt root directory` or `C:\Windows\System32`.





# Troubleshooting

## IP changed
Sometimes your ip changes & LPRT will not recognize these changes.
You need to manually adjust the ip adress in `{ROOT}obs_settings.json`

## Password wrong
Simply adjust your `password` in `{ROOT}obs_settings.json`
> [!IMPORTANT]
> If you're issue is not listed here, then please create an issue for this.

## Audacity connection is sometimes pure bs
Trouble while setting up Audacity? Thats a common problem, please create an issue for this.