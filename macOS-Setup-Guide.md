## Requirements

- [BlackHole 16ch](https://existential.audio/blackhole/)

## Setup

Setup on macOS is pretty straightforward, it just requires a small tweak on the secondary audio side of things.

1. Install and run BlackHole
2. Set your macOS audio output to "BlackHole 16ch"

![Screenshot 2022-06-10 at 12 32 20](https://user-images.githubusercontent.com/14252117/173056034-eb2f8e95-a663-421b-a1dd-6078a3beb960.png)

3. Launch MusicDuck: you *do not* need to give MusicDuck access to your files, but you **do** need to give it access to your "microphone" (which in this case will be the BlackHole outlets)
4. Make sure you're using Core Audio as a driver, BlackHole 16ch as input, and your default speakers as output.

![Screenshot 2022-06-10 at 12 32 48](https://user-images.githubusercontent.com/14252117/173056101-63b7b19f-5f1c-42df-8d3d-597775a067ab.png)

5. Launch your secondary audio source (I am going to use Reaper as an example, but it can be anything that is able to reroute its audio out to channels 3 and 4)
6. Make sure you choose BlackHole 16ch as your audio device

![Screenshot 2022-06-10 at 12 35 10](https://user-images.githubusercontent.com/14252117/173056422-8b26d63e-2714-4c1f-a4f3-bd21ad3fd6f4.png)

7. Set your master track to output from channels 3 and 4

You're set! Every time something will play out of Reaper, your music will be lowered and remain like that until you're done.
