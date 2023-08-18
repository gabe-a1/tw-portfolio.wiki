## The benefits of capturing OBS footage as an unlisted YouTube stream
OBS is a popular recording tool for capturing your gameplay or other desktop media. However, these recordings take up significant disk space that you must eventually delete. You can avoid this storage issue by privately streaming your OBS footage to YouTube, where YouTube creates an unlisted stream replay from your OBS footage instead of OBS creating a local recording. Creating unlisted stream replays instead of local recordings allows you to maintain hours of footage without consuming disk space.
## Table of contents
**1. [Before you begin](#before-you-begin)**

**2. [Add your microphone, audio and gameplay sources on OBS](#add-your-microphone-audio-and-gameplay-sources-on-obs)**

**3. [Configure your YouTube and OBS settings](#configure-your-youtube-and-obs-settings)**

**4. [Stream your OBS footage to YouTube](#stream-your-obs-footage-to-youtube)**

## Before you begin
1. Create a [YouTube account](https://support.google.com/youtube/answer/161805?hl=en&co=GENIE.Platform%3DDesktop).
2. Download the latest release of [OBS Studio](https://obsproject.com) for your computers operating system.

## Add your microphone, audio and gameplay sources on OBS


1. Open OBS, click `+` from the `Scenes` panel on the bottom left, name your Scene, then click `OK`.

2. Click `+` from the `Sources` panel on the bottom left and add these 3 sources:

   - To add your microphone, click `Audio Input Capture`, enter a name for the source, click `OK` > `Device`, select your microphone, then click `OK`.

   - To add your desktop audio, click `Audio Output Capture`, enter a name for the audio source, click `OK`>`Device`, select your desktop audio, then click `OK`.

   - To add your gameplay footage, click `Game Capture` > `Mode` > `Capture any fullscreen application` >`OK`.
     - If your game is not a fullscreen application, click `Mode`>`Capture Specific Window`, run your game in a separate window, select your game from the `Window` dropdown menu, then click `OK`.



**Result:** while your game is running, a live replay of its footage appears in the OBS preview screen with your audio levels displayed in the `Audio Mixer` panel at the bottom. You are ready to configure your YouTube and OBS settings. 



## Configure your YouTube and OBS settings


1. Navigate to the YouTube [Channel Dashboard](https://studio.YouTube.com) and log in to your YouTube account.
2. At the top right of the Channel Dashboard, click `CREATE` > `Go live` to open the Livestream Page. 
   * If it's your first time opening the Livestream Page, click through the welcome prompts by clicking `Start (Right now)` > `Go (Streaming Software)` > `No, it's not made for kids` > `Save`.
  

3. Set your stream visibility to unlisted by clicking `Edit` at the top right, then scroll down to click `Visibility` > `Unlisted` > `Done` > `Save`.



4. Copy the `Stream Key` to your clipboard by clicking `Copy`. **Do not share your Stream Key with anyone.**
   > The Stream Key is the address to your YouTube livestream. If another person has your Stream Key, they could use it to stream their own footage to your YouTube account.

5. Paste your `Stream Key` into OBS at `File` > `Settings` > `Stream` > `Stream Key`. 

6. While at the `Stream` settings menu, Click `Service` > `YouTube - RTMPS` > `OK`. 

7.  Configure your stream and video quality settings by clicking `File` > `Settings` > `Output` or `Video`, then input the recommended [settings](https://support.google.com/youtube/answer/2853702?hl=en) for these menus.


**Result:** your OBS is connected to your YouTube account and you have the appropriate settings to stream your OBS footage to YouTube.



## Stream your OBS footage to YouTube

1. Open OBS, your game of choice, and your Livestream Page ( [Channel Dashboard](https://studio.YouTube.com) > `CREATE` > `Go live` ).
   
2. Click `Start Streaming` on the bottom right of OBS. 
   *   This button turns into a `Stop Streaming` button that you press again to stop your stream.
   



**Result:** the YouTube Livestream Page shows a live replay of your OBS footage. When you stop your stream, a stream replay/recording appears at [Channel Dashboard](https://studio.YouTube.com) > `Content` > `Live` as a private, sharable video link.





