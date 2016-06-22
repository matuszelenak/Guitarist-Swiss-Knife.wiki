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
* [Metronome](https://github.com/matuszelenak/Guitarist-Swiss-Knife/wiki/User-Documentation#metronome)
* [Tuner](https://github.com/matuszelenak/Guitarist-Swiss-Knife/wiki/User-Documentation#tuner)
* [Chords](https://github.com/matuszelenak/Guitarist-Swiss-Knife/wiki/User-Documentation#chords)
* [Songs](https://github.com/matuszelenak/Guitarist-Swiss-Knife/wiki/User-Documentation#songs)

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

Using this activity, you can easily find any chord and numerous ways how to play it on a guitar.

### Modifiers
You can choose the root tone of a chord by clicking on the text field in the upper left corner of the modifier section.
![Choosing the root tone](root_choosing)
You will be presented with a dialog in which you can select from any of the 12 base tones. Clicking one of them sets the root tone, clicking cancel will preserve the currently selected root tone.
![Picking root tone](root_dialog)
The text field to the right of the root tone contains tones included in the currently constructed chord. 
Tapping it will cause the application to play the chord by strumming the strings of the virtual guitar according to the chosen fingering layout. You can use this to determine which patterns sound better than others when picking a way to play the chord.

Below the root tone field, there are groups of modifiers. By altering them by checking/unchecking, you are able to modify the constructed chord to your heart's pleasure (but still within the bounds of the music theory). The effects of the modifiers can be easily infered from their names, provided you have at least some knowledge of musical scales and chord patterns (e.g. checking the modifier _5#_ will add the 5th tone of the harmonic scale raised by a half tone).
Some of these modifiers have bindings between them, which causes the behaviour of some of them to be dependend on other modifiers. Listing all of the implemented dependencies here would be exhausting and mostly useless, so we recommend playing around with the application to figure some of them out.

The bottom-most text field under the modifiers shows you the tones in the harmonic scale from which the chord is being derived.

### Finger layout schematics

On the left/top side of the screen (depending on your screen orientation) you can find a large schematic showing you (by default) an optimal fingering layout for the current chord. In the current release, the word "optimal" is quite questionable since the rating function for a layout is quite simplistic and the algorithm for generating the layours is yet to consider barre chords. 

Right below the main schematic image you can find a scrollable list of thumbnails schematics for alternative fingering layouts. Scrolling this list to the right/bottom will reveal increasingly harder fingering layouts.
Schematics follow an intuitive and generally applied way of showing the guitar neck positioned vertically with the neck nut being on the top. Each guitar fret is labeled with its order number counting from the nut. The neck has 6 strings ordered and tuned the same way they should be on an acoustic guitar. 

A white dot on the intersection of a string and a fret indicates that a finger should be placed there.
The text above each of the strings either shows which tone will be played by that string given the layout, or that the string shouldn't be played at all if the text is an _x_.

In case the current chord is impossible to play on the guitar (e.g. contains 7 different tones) there won't be any schematics to show.

## Songs