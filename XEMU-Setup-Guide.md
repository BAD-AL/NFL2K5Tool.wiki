# NFL2K5 XEMU setup Guide

Playing NFL2K5 on XEMU can be awesome!

First, there are a few things that you will want to do:
1. Download and setup XEMU for basic usage.
1. Configure Networking (so that we can use FTP and configure video modes)
1. Transfer Save Files 

[XEMU Website](https://xemu.app/)

[Basic setup video](https://youtu.be/qaRnM5DW2Tw?si=AW0SozDYulVsEz8_)
 * This video will get you setup Quickly for basic XEMU usage.

[Networking Setup Video](https://www.youtube.com/watch?v=RdnhiXPdlgE)
 * Setup XEMU so that we can FTP to the HDD (with the HEXEN iso mentioned below).
 * [Networking setup documentation from XEMU website](https://xemu.app/docs/networking/ )

[HEXEN Dash ISO](https://drive.google.com/file/d/1QHfaJB5ZiyBDtXIFAIjdcosOa1hoksba/view)
 * This is an easy to use dashboard that will enable file transfer onto and off of your XEMU HDD.
 * You can use this to transfer DLC files onto your XEMU and launch the DLC installers.
 * If you have other apps on your Modded OG XBOX you can copy them from there and over onto onto your XEMU HDD using this.
 * You can use this to launch XBMC to configure Video settings (Widescreen, 720p)


## Transfer Saves to XEMU
Once you have networking setup you can use FileZilla to FTP over the gamesaves just like on a modded OG XBOX.
 * Load up Hexen2018 iso (may require restart after loading iso [Ctrl+R])
 * Connect via FileZilla (127.0.0.1; 2121 as in the XEMU instructions)
 * Navigate to '/E/UDATA/53450030/' and transfer files/folders.

**Note:** You need to follow the Networking setup instructions; just connecting to "127.0.0.1:2121" will not work without doing the XEMU networking setup.

## Memory Card
XEMU has memory card support, but does not yet have an easy GUI configuration option. [See this for memory Unit configuration](https://xemu.app/docs/xmus/)
