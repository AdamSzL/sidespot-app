<h3 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/name-dark.png">
    <img src="images/name-light.png" width="247" alt="Sidespot">
  </picture>
</h3>

<p align="center">
  <b>Every rep, seen.</b>
</p>

<p align="center">
  Watches your workout through the phone's camera,<br>
  counts your reps out loud and tells you when to go deeper.
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=app.sidespot"><img src="images/google-play.png" width="188" alt="Get it on Google Play"></a>
</p>

<p align="center">
  <img src="images/squat.png" width="23%" alt="A squat being counted, with a skeleton drawn over the person">&nbsp;
  <img src="images/setup.png" width="23%" alt="The app asking the person to turn side-on to the phone">&nbsp;
  <img src="images/summary.png" width="23%" alt="A workout's summary, with the depth of every rep">&nbsp;
  <img src="images/stats.png" width="23%" alt="The Stats screen, with training days and reps per week">
</p>

## What it does

Prop your phone up, step back so it sees you from the side, and start your set.

- **Counts squats and push-ups** out loud, so you never have to look at the screen.
- **Times planks**, and only while you hold the position.
- **Grades how deep every rep went**, and says "Go deeper" while you can still fix it.
- **Keeps your history and stats** on your phone.

It's free, with no ads and no account. The camera picture is analyzed on the phone and never leaves it.

## How it works

**The phone does all the seeing.** MediaPipe's Pose Landmarker finds 33 points on the body in each camera frame. Everything after that is geometry written by hand, not a second model, so every count and correction can be explained.

**A squat is counted by how far the hips drop, not by the knee angle.** Lifting one knee bends it as far as a squat does. The hips only drop when you really squat. The drop is measured in lengths of your own thigh, so your height and distance from the phone don't matter.

**It would rather refuse than count badly.** From the front, a camera can't tell how deep a squat is. So a set starts only when you're side-on with your whole body in the picture, and until then the app tells you what to fix.

**Tests replay real sets.** Filmed sets are stored as body positions instead of video, 89 recordings so far. The tests run them through the same code as the app and check what it would count and say. Thresholds are set from these recordings, not guessed.

**The logic doesn't know about Android.** Counting, grading and choosing what to say are in pure Kotlin modules, so they are tested without a phone.

## Built with

Kotlin, Jetpack Compose, Material 3 Expressive, Navigation 3, CameraX, MediaPipe, Room, DataStore, Hilt, Coroutines and Ktor, in a multi-module Gradle project.

## About this repository

This is the app's public page. The source code is private.

- **Website:** [sidespot.app](https://sidespot.app)
- **Feedback:** [feedback@sidespot.app](mailto:feedback@sidespot.app)
- **Privacy policy:** [sidespot.app/privacy](https://sidespot.app/privacy/)

Made by [Adam Szlósarczyk](https://github.com/AdamSzL).

<sub>Google Play and the Google Play logo are trademarks of Google LLC.</sub>
