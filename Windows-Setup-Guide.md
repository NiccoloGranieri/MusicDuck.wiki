## Requirements

- [ASIO4ALL](https://www.asio4all.org/)
- [ASIO Link Pro Tool](https://give.academy/downloads/2018/03/03/ODeusASIOLinkPro/)

## Setup

Setup on Windows is a bit more convoluted due to the lack of good internal audio re-routing apps. If you do have an app or an audio interface that allows you to easily loop back or route audio you might have a much better time setting this up.

1. Install ASIO4ALL, an audio driver for Windows that gives you a bit more flexibility than the inbuilt one
2. [Download](https://give.academy/downloads/2018/03/03/ODeusASIOLinkPro/) ASIO Link Pro Tool and both patches
3. Install ASIO Link Pro Tool and patch it following this [guide](https://www.youtube.com/watch?v=TxxVmvcaSTs)
4. Launch ASIO Link Pro Tool and press START ASIO
5. Upload the patch bay provided below (MusicDuck.OAS) in order not to have to tinker with this (you can find a detailed explanation of the patch bay below).

[MusicDuck.OAS.zip](https://github.com/NiccoloGranieri/MusicDuck/files/8878560/MusicDuck.OAS.zip)

6. Launch MusicDuck
7. Make sure you're using ad_portaudio Windows WDM-KS as a driver (this is the only one that allowed me to take advantage of 4 inputs), Multitrack Recorder (ASIOVADPRO Wave1) as input, and Speakers (ASIOVADPRO Wave3) as output.

![Screenshot 2022-06-10 124844](https://user-images.githubusercontent.com/14252117/173059327-52e8d37a-2f24-4276-b4e9-7286bdfa9af8.png)

8. Launch your secondary audio source (I am going to use Reaper as an example)
9. Make sure you choose WaveOut as your audio system, and Speakers 02 (ASIOVADPRO Driver)

![Screenshot 2022-06-10 124958](https://user-images.githubusercontent.com/14252117/173059386-73adf3f4-b20e-4640-a7ff-db6f64a0606d.png)

10. Make sure that under your System Sound Windows preferences you have set the output of the app that you are using to play music to Speakers 04 (ASIOVADPRO Driver).
11. Play your music out of your favorite music player (I am using YouTube on Microsoft Edge for this example).

You're set! Every time something will play out of Reaper, your music will be lowered and remain like that until you're done.

## Patch Bay

![Screenshot 2022-06-10 125354](https://user-images.githubusercontent.com/14252117/173059442-cc74a987-e7df-414e-920b-57f2e3ddbc24.png)

Reading the patch bay to the top down:

- The two cables coming out of SPEAKERS IN 02 are the ones that take the sound from Reaper, and bring it to channels 3 and 4 of MusicDuck. This is because we have specified in the Reaper settings to output from Speakers 02 (ASIOVADPRO Driver).
- The next two cables coming out of SPEAKERS IN 03 are the ones coming out of MusicDuck and getting played by our system. This is because we have set the output of MusicDuck to Speakers (ASIOVADPRO Wave3) as output.
- The last two cables coming out of SPEAKERS IN 04 are the ones that bring the sound of our music system to the inlets 1 and 2 of MusicDuck. This is because we have set the output of Microsoft Edge to Speakers 04 (ASIOVADPRO Driver).
- All the 4 channels of ASIO HOST IN MIX get passed to ASIOVADPRO MIX OUT 01, and fed to MusicDuck. This is because we have set MusicDuck's input to Multitrack Recorder (ASIOVADPRO Wave1).

It's a bit convoluted but it works, and it should give you the knowledge to tweak the patch bay if needed.

P.S. As I stated above, this can all be avoided if your audio interface allows you to loopback audio channels.