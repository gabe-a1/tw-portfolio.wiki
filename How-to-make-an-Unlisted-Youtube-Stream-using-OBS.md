> **Disclaimer: This is a sample document for @gabe-a1's technical writing portfolio. @gabe-a1 is not affiliated with Youtube or OBS. This document is for example purposes only, and content may be incorrect/outdated as of June 24, 2023.**

# Concept - How to make an Unlisted Youtube Stream with OBS
OBS is a free software for recording gameplay and other media on your desktop. Long OBS recordings can take up significant disk space on your computer, but you can save this disk space by instead storing your recordings to Youtube Studio as an Unlisted Stream Replay. This "Unlisted" privacy setting hides your livestream/recording to the public, but still allows it to be shared with friends by sharing a link.

## Table of Contents
### [Task 1](#task-1---set-up-your-audio-microphone-and-gameplay-sources-on-obs) - Add your Audio, Microphone, and Gameplay Sources on OBS

### [Task 2](#task-2---configure-your-youtube-and-obs-settings) - Configure your Youtube and OBS Settings

### [Task 3](#task-3---starting-your-unlisted-stream-and-accessing-the-stream-recording) - Start your Unlisted Stream

### [Reference](#reference) - Recommended Video and Output Settings


# Task 1 - Add your Audio, Microphone, and Gameplay Sources on OBS
**Prerequisite -** Navigate to [obsproject.com](https://obsproject.com) and download the latest release of OBS Studio for your computer's operating system.

1. Launching OBS, create and name a scene by clicking `+` from the `Scenes` panel.
2. Create and name 3 Sources for this scene by clicking `+` from the `Sources` panel.
   * Click `Audio Input Capture` to add your microphone.
   * Click `Audio Output Capture` to add your desktop audio.
   * Click `Game Capture` to add your gameplay footage. 
  
<img src="https://i.imgur.com/MkfXlTZ.png"  width="600" height="400">




3. Name your source, then click OK.

<img src="https://i.imgur.com/qzcbptN.png" width="320" height="320">

4. A properties window will prompt you to select a device for that source.
    * For the `Audio Input Capture` and `Audio Output Capture` sources, click the `Device` dropdown menu and select your device corresponding to the source type. Click Ok.
    * For the `Game Capture` source, click `Mode` > `Capture any fullscreen application` > `OK`.
      * If your game is not a fullscreen application, click > `Mode` > `Capture Specific Window`, launch your game, then select your game from the `Window` dropdown menu.

<img src="https://i.imgur.com/1iYjd4p.png"  width="640" height="320">

## Result
Upon launching your game, a live preview of your gameplay footage will appear in the OBS preview screen with your audio levels displayed in the `Audio Mixer` section. You are now ready to configure your stream and video settings for OBS and Youtube. 

<img src="https://i.imgur.com/CIKS55c.png"  width="600" height="400">

---

# Task 2 - Configure your Youtube and OBS Settings
**Prerequisite -** Create a [Youtube account](https://support.google.com/youtube/answer/161805?hl=en&co=GENIE.Platform%3DDesktop&oco=1) that will host your stream recordings.

1. Navigate to the Youtube [Channel Dashboard](https://studio.youtube.com) and log in to your Youtube account.
2. At the Channel Dashboard, click `CREATE` > `Go live` to open the Livestream page. 

<img src="https://i.imgur.com/wM6uBaA.png"  width="450" height="360">
   * If it's your first time opening the Livestream page, you will be greeted with several settings prompts. For these prompts, click `Start  (Right now)` > `Go (Streaming Software)` > `No, it's not made for kids` > `Save`.



3. Change your stream visibility by clicking `Edit` > scroll down to click `Visibility` > `Unlisted` > `Done` > `Save`.

<img src="https://i.imgur.com/CfmeHBe.png"  width="550" height="360">

4. Copy the `Stream Key` to your clipboard by clicking `Copy`. **Do not share your Stream Key with anyone.**

5. Paste your `Stream Key` into OBS at `File` > `Settings` > `Stream` > `Stream Key`. 

6. While at the `Stream` Settings menu, Click `Service` > `Youtube - RTMPS` > `OK`. Now your OBS preview connected to your Youtube account.

<img src="https://i.imgur.com/baDuJi0.png"  width="780" height="400">

7.  Configure your stream's video quality settings by clicking `File` > `Settings` > `Output` or `Video`, then input the recommended [settings](#reference) for these menus.


## Result
* Your OBS footage can now be streamed to Youtube with the appropriate privacy and video settings.

---

# Task 3 - Start your Unlisted Stream

1. Launch OBS, your game of choice, and your Livestream page ( [Channel Dashboard](https://studio.youtube.com) > `CREATE` > `Go live` ).
2. To start your Unlisted Stream, go to OBS and click `Start Streaming`. 
   *   This button will turn into a `Stop Streaming` button that you can press again when you're done streaming.
   

## Result
 *   The Livestream page will show a live replay of your OBS footage. 
 * When you stop your stream, a replay of the stream will be stored at [Channel Dashboard](https://studio.youtube.com) > `Content` > `Live` .
* You can view and share a replay by clicking a stream replay from the `Live` list, then copying blue the `Video Link`.

<img src="https://i.imgur.com/JagdNz3.png"  width="550" height="400">



---


# Reference
### Some recommended `Video` and `Output` settings according to [Youtube Help](https://support.google.com/youtube/answer/2853702?hl=en).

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


*Choose a number within this range.
