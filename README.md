![Nestling · Networked baby monitor](assets/header.svg)

# Nestling

Our baby monitor has trouble getting a signal through the concrete between floors. I used the Wi-Fi we already have to carry the audio and video instead.

I built Nestling to let two people use the same camera without having to agree on how to listen. One can leave the audio on with the phone locked. The other can watch the video and hear the room only when there’s a sound.

<a href="assets/nestling-live-screen.png"><img src="assets/nestling-live-screen.png" alt="Nestling showing a live view of a Christmas tree, the sound meter and continuous listening with background audio on" width="360"></a>

*The live screen on an Android phone. With background audio on, I can turn off the screen and keep listening.*

## What happens when the room goes quiet

If a baby monitor goes quiet, how do you know it’s still working?

In **On sound** mode, the app keeps a fraction of a second of audio in memory. When a sound crosses the threshold, playback starts just before it. That way, you hear the beginning of the sound that triggered it.

Even with the room muted, the meter still moves. The app checks whether audio is arriving and playing, and whether new video frames are reaching the screen. If the video stalls, it hides the last frame so a frozen picture can’t pass for a live one.

<a href="assets/alerts.png"><img src="assets/alerts.png" alt="Sound sensitivity, separate connection and frozen video alerts, alert volume and Test alert button" width="360"></a>

*Settings from an Android interface test. You can adjust sound sensitivity and test the alert volume separately.*

## How it works

<a href="assets/workflow.svg"><img src="assets/workflow.svg" alt="A USB webcam feeds an OpenWrt router. Its Go relay serves two Android phones with independent listening settings." width="900"></a>

The webcam encodes the video. A Go service on a small OpenWrt router reads the video and stereo audio once and sends them over separate encrypted connections. Each phone has its own queue, so a slow connection on one phone doesn’t hold up the other.

I built the Android app in Kotlin with Jetpack Compose. A foreground service keeps the connection open when the screen locks. The audio and video stay on the local network.

## What I’ve tested

During development, I checked simultaneous viewing on two phones, listening with both screens locked, and video in a floating window. I also checked that the meter still worked while muted and that both alert tones were audible.

**Version 1.0.1 is still in testing.** A ringing sound during playback remains unresolved. Overnight use and recovery after the router loses power still need testing. I’d keep a separate working monitor in use during these trials.

---

[Chad Ruppert](https://www.chadruppert.com) · [More projects](https://github.com/sirchad89)
