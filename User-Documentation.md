# Installing the application

Since the application is not yet on the official Google Play store, you need to download the .apk file from the [release]() section of Github repository and install it manually.
You might need to enable "Unknown sources" option in your devices' settings.
In case you wish to install the app using your PC, make sure you have Android Debug Bridge installed and then simply issue
the command

>*adb install _path_to_pk_*

or if you wish to install to your sdcard instad

>*adb install -s _path_to_pk_*

# Launching the application
Upon the launch of the application, you will be presented with a screen with a list of options:
* [Metronome](https://github.com/matuszelenak/Guitarist-Swiss-Knife/wiki/User-Documentation#Metronome)
* [Tuner](https://github.com/matuszelenak/Guitarist-Swiss-Knife/wiki/User-Documentation#Tuner)
* [Chords](https://github.com/matuszelenak/Guitarist-Swiss-Knife/wiki/User-Documentation#Chords)
* [Songs](https://github.com/matuszelenak/Guitarist-Swiss-Knife/wiki/User-Documentation#Songs)

## Metronome

This activity does what the name suggests: it can be used as a metronome.

Each individual beat the metronome emits is visually represented by a circle, which is normally hollow but becomes filled
once the corresponding beat happens. 

Beats give audio cue: normal beats are lower pitched, the first beat of the time signature is always accentuated by a higher pitch.

You can adjust the tempo of the metronome beats using the slider or the *+* and *-*. The number with a _bpm_ suffix indicates current settings for _beats per minute_. The expression in the brackets after it is a common name for the currently set tempo.


The structure of the time signature can be altered using the two spinner selectors:
* Selector for the number of beats (notes) in the time signature
* Selector for the note fractioning

The metronome can be toggled on and off using the _Start/Stop_ button.

## Tuner

The default visualization acts like an equalizer: given a sound input, it analyses the sound and outputs the frequency graph on the screen - the _x_ axis represents the frequency spectrum (with frequency increase from the left side of a graph) while the _y_ axis represents the amplitude of the frequency (increasing from the bottom)

Alternative visualization instead presents you with a gauge meter.

The needle of the gauge indicates the current sound input prevalent frequency, using the deviation of the needle as a measure of the frequency deviation from the nearest "clear" tone.

Deviation to the left indicates a frequency below and deviation to the right indicates a frequency above the nearest "clear" tone (e.g. 430Hz frequency is deviated to the bottom from the 440Hz A tone, so the needle would deviate left slightly).

You can switch between the two visualizations by swiping sideways on the screen.

## Chords

## Songs