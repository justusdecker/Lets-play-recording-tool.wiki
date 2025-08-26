# Troubleshooting


## IPV6 & IPV4 confusion
Sometimes OBS shows you the IPV6 instead of the IPV4.
You need to open `cmd` & type in `ipconfig`
Look for the IPV4 Address, copy this into LPRT - OBS Settings.

## IP changed
Sometimes your ip changes & LPRT will not recognize these changes.
You need to manually adjust the ip adress in `{ROOT}obs_settings.json`

## Password wrong
Simply adjust your `password` in `{ROOT}obs_settings.json`
> [!IMPORTANT]
> If you're issue is not listed here, then please create an issue for this.

## Audacity connection is sometimes pure bs
Trouble while setting up Audacity? Thats a common problem, please create an issue for this.

# Known Issues

## LPRT connecting while OBS is recording
This is a rare issue but can still ruin your day, if you are not careful!

Make sure that OBS is not recording while connecting!