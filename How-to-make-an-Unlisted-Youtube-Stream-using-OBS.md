> **Disclaimer: This is a sample document for @gabe-a1's technical writing portfolio. @gabe-a1 is not affiliated with Youtube or OBS. This document is for example purposes only, and content may be incorrect/outdated as of June 24, 2023.**

# Concept - How to make an Unlisted Youtube Stream with OBS
OBS is a free software for recording gameplay and other media on your desktop. Long OBS recordings can take up significant disk space on your computer, but you can avoid this by storing your recordings as an _Unlisted_ Stream Replay on Youtube. The Unlisted privacy setting hides your livestream/recording to the public while still allowing it to be shared with a link.

## Table of Contents
[**Task 1**](#task-1---add-your-audio-microphone-and-gameplay-sources-on-obs) - Add your Audio, Microphone, and Gameplay Sources on OBS

[**Task 2**](#task-2---configure-your-youtube-and-obs-settings) - Configure your Youtube and OBS Settings

[**Task 3**](#task-3---start-your-unlisted-stream) - Start your Unlisted Stream

[**Reference**](#reference) - Recommended Video and Output Settings


# Task 1 - Add your Audio, Microphone, and Gameplay Sources on OBS
**Prerequisite -** Download the latest release of [OBS Studio](https://obsproject.com)  for your computer's operating system.

1. Launch OBS, then create and name a scene by clicking `+` from the `Scenes` panel.
2. Create and name 3 Sources for this scene by clicking `+` from the `Sources` panel.
   * Click `Audio Input Capture` to add your microphone.
   * Click `Audio Output Capture` to add your desktop audio.
   * Click `Game Capture` to add your gameplay footage. 
  
<img src="https://i.imgur.com/STzHQBS.png"  width="680" height="400">




3. Name your source, then click OK.

<img src="https://i.imgur.com/qzcbptN.png" width="360" height="360">

4. A properties window prompts you to select a device for that source.
    * For the `Audio Input Capture` and `Audio Output Capture` sources, click `Device`, then select your device corresponding to the source type. Click OK.
    * For the `Game Capture` source, click `Mode` > `Capture any fullscreen application` > `OK`.
      * If your game is not a fullscreen application, click > `Mode` > `Capture Specific Window`, launch your game, then select your game from the `Window` dropdown menu. Click OK.

<img src="https://i.imgur.com/1iYjd4p.png"  width="750" height="360">

## Result
Upon launching your game, a live preview of your gameplay footage appears in the OBS `Preview Screen` with your audio levels displayed in the `Audio Mixer` section. You are now ready to configure your settings for OBS and Youtube. 

<img src="https://i.imgur.com/CIKS55c.png"  width="600" height="400">



# Task 2 - Configure your Youtube and OBS Settings
**Prerequisite -** Create a [Youtube account](https://support.google.com/youtube/answer/161805?hl=en&co=GENIE.Platform%3DDesktop&oco=1).

1. Navigate to the Youtube [Channel Dashboard](https://studio.youtube.com) and log in to your Youtube account.
2. At the Channel Dashboard, click `CREATE` > `Go live` to open the Livestream page. 

<img src="https://i.imgur.com/619NODN.png"  width="329" height="260">

   * If it's your first time opening the Livestream Page, you will be greeted with several settings prompts. For these prompts, click `Start  (Right now)` > `Go (Streaming Software)` > `No, it's not made for kids` > `Save`.



3. Set your stream visibility to Unlisted by clicking `Edit`, then scrolling down to click `Visibility` > `Unlisted` > `Done` > `Save`.

<img src="https://i.imgur.com/CfmeHBe.png"  width="780" height="480">

4. Copy the `Stream Key` to your clipboard by clicking `Copy`. **Do not share your Stream Key with anyone.**

5. Paste your `Stream Key` into OBS at `File` > `Settings` > `Stream` > `Stream Key`. 

6. While at the `Stream` settings menu, Click `Service` > `Youtube - RTMPS` > `OK`. Your OBS preview is now connected to your Youtube account.

<img src="https://i.imgur.com/baDuJi0.png"  width="820" height="420">

7.  Configure your stream's video quality settings by clicking `File` > `Settings` > `Output` or `Video`, then input the recommended [settings](#reference) for these menus.


## Result
* Your OBS and can now be streamed to Youtube with the appropriate privacy and video settings.



# Task 3 - Start your Unlisted Stream

1. Launch OBS, your game of choice, and your Livestream Page ( [Channel Dashboard](https://studio.youtube.com) > `CREATE` > `Go live` ).
2. Start your Unlisted Stream by clicking `Start Streaming` on OBS. 
   *   This button turns into a `Stop Streaming` button that you press again to stop your stream.
   

## Result
 *   The Youtube Livestream Page shows a live replay of your OBS footage. 
 * When you stop your stream, a replay of the stream is stored at [Channel Dashboard](https://studio.youtube.com) > `Content` > `Live` .
* View and share this Stream Replay by clicking on it from the `Live` list, then by clicking or copying the blue `Video Link`.

<img src="https://i.imgur.com/FduteCy.png"  width="650" height="480">





# Reference
### Recommended `Video` and `Output` settings according to [Youtube Help](https://support.google.com/youtube/answer/2853702?hl=en).

|Your Desired Resolution and Framerate| Video: Output (Scaled) Resolution |Video: Common FPS Values|Output: Video Bitrate (Kbps)*|
|:---:|:---:|:---:|:---:|
|480p 30fps|854x480|30|500–2,000|
|720p 30fps|1280x720|30|1,500–4,000|
|720p 60fps|1280x720|60|2,250–6,000|
|1080p 30fps|1920x1080|30|3,000–6,000|
|1080p 60fps|1920x1080|60|4,500–9,000|
|1440p 30fps|2560x1440|30|6,000–13,000|
|1440p 60fps|2560x1440|60|9,000–18,000 |
|4K 30fps|3840x2160|30|13,000-34,000|
|4K 60fps|3840x2160|60|20,000-51,000|


*Choose a number within this range.*Choose a number within this range.