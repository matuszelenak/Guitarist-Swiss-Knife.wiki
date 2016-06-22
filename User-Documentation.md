# Installing the application

Since the application is not yet on the official Google Play store, you need to download the .apk file from the [release](https://github.com/matuszelenak/Guitarist-Swiss-Knife/releases) section of Github repository and install it manually.
You might need to enable "Unknown sources" option in your devices' settings.
In case you wish to install the app using your PC, make sure you have Android Debug Bridge installed and then simply issue
the command

>*adb install _path_to_apk_*

or if you wish to install to your sdcard instead

>*adb install -s _path_to_apk_*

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

![Metronome](https://people.ksp.sk/~matus/user_wiki_img/Metronome.png)

Beats give audio cue: normal beats are lower pitched, the first beat of the time signature is always accentuated by a higher pitch.

You can adjust the tempo of the metronome beats using the slider or the *+* and *-*.

![Metronome controls](https://people.ksp.sk/~matus/user_wiki_img/Metronome_controls.png)

The number with a _bpm_ suffix indicates current settings for _beats per minute_. The expression in the brackets after it is a common name for the currently set tempo.


The structure of the time signature can be altered using the two spinner selectors:

![Metronome Spinners](https://people.ksp.sk/~matus/user_wiki_img/Metronome_spinners.png)
* Selector for the number of beats (notes) in the time signature
* Selector for the note fractioning

The metronome can be toggled on and off using the _Start/Stop_ button.

## Tuner

The default visualization acts like an equalizer: given a sound input, it analyses the sound and outputs the frequency graph on the screen - the _x_ axis represents the frequency spectrum (with frequency increase from the left side of a graph) while the _y_ axis represents the amplitude of the frequency (increasing from the bottom)

![Equalizer](https://people.ksp.sk/~matus/user_wiki_img/Equalizer.png)

Alternative visualization instead presents you with a gauge meter.

![Gauge](https://people.ksp.sk/~matus/user_wiki_img/Gauge.png)

The needle of the gauge indicates the current sound input prevalent frequency, using the deviation of the needle as a measure of the frequency deviation from the nearest "clear" tone.

Deviation to the left indicates a frequency below and deviation to the right indicates a frequency above the nearest "clear" tone (e.g. 430Hz frequency is deviated to the bottom from the 440Hz A tone, so the needle would deviate left slightly).

You can switch between the two visualizations by swiping sideways on the screen.

## Chords

Using this activity, you can easily find any chord and numerous ways to play it on a guitar.

#### Modifiers
You can choose the root tone of a chord by clicking on the text field in the upper left corner of the modifier section.

![Choosing the root tone](https://people.ksp.sk/~matus/user_wiki_img/Root_choose.png)

You will be presented with a dialog in which you can select from any of the 12 base tones. Clicking one of them sets the root tone, clicking cancel will preserve the currently selected root tone.

The text field to the right of the root tone contains tones included in the currently constructed chord. 
Tapping it will cause the application to play the chord by strumming the strings of the virtual guitar according to the chosen fingering layout. You can use this to determine which patterns sound better than others when picking a way to play the chord.

![Chord Tones](https://people.ksp.sk/~matus/user_wiki_img/Chord_tones.png)

Below the root tone field, there are groups of modifiers. By altering them by checking/unchecking, you are able to modify the constructed chord to your heart's pleasure (but still within the bounds of the music theory). The effects of the modifiers can be easily infered from their names, provided you have at least some knowledge of musical scales and chord patterns (e.g. checking the modifier _5#_ will add the 5th tone of the harmonic scale raised by a half tone).
Some of these modifiers have bindings between them, which causes the behaviour of some of them to be dependend on other modifiers. Listing all of the implemented dependencies here would be exhausting and mostly useless, so we recommend playing around with the application to figure some of them out.

![Chord Modifiers](https://people.ksp.sk/~matus/user_wiki_img/Chord_mod.png)

The bottom-most text field under the modifiers shows you the tones in the harmonic scale from which the chord is being derived.

![Scale](https://people.ksp.sk/~matus/user_wiki_img/Chord_scale.png)

#### Finger layout schematics

On the left/top side of the screen (depending on your screen orientation) you can find a large schematic showing you (by default) an optimal fingering layout for the current chord. In the current release, the word "optimal" is quite questionable since the rating function for a layout is quite simplistic and the algorithm for generating the layours is yet to consider barre chords. 

![Main Schematic](https://people.ksp.sk/~matus/user_wiki_img/Schematic_main.png)

Right below the main schematic image you can find a scrollable list of thumbnails schematics for alternative fingering layouts. Scrolling this list to the right/bottom will reveal increasingly harder fingering layouts.

![Alternative Schematics](https://people.ksp.sk/~matus/user_wiki_img/Schematics_alt.png)

Schematics follow an intuitive and generally applied way of showing the guitar neck positioned vertically with the neck nut being on the top. Each guitar fret is labeled with its order number counting from the nut. The neck has 6 strings ordered and tuned the same way they should be on an acoustic guitar.

A white dot on the intersection of a string and a fret indicates that a finger should be placed there.
The text above each of the strings either shows which tone will be played by that string given the layout, or that the string shouldn't be played at all if the text is an _x_.

In case the current chord is impossible to play on the guitar (e.g. contains 7 different tones) there won't be any schematic to show.

## Songs

### Structure

This activity contains the database of songs that are stored inside the device memory and provides means of modifying that database.

![Song_database](https://people.ksp.sk/~matus/user_wiki_img/Song_database.png)

By default, the songs inside the database are organized into a hierarchy tree structure, similar to a directory structure that you might have on your PC. 

The "folder" of the highest layer contains the list of "directories" labeled with the names of artists.
Each artist directory contains a list of album "directories" and each of those contains a list of song title "directories". Since there can be several types of music notations for each song, the song "directory" can offer several of these "types" listed.

Clicking on the type brings up an activity inside which you can view and to some extent even modify the selected song.
We will cover [this activity](https://github.com/matuszelenak/Guitarist-Swiss-Knife/wiki/User-Documentation/#song-viewing) later.

Navigating to arbitrary (already visited) layers of the structure tree is possible by utilizing the row of buttons above the current list.

![Navigation Buttons](https://people.ksp.sk/~matus/user_wiki_img/Nav_btns.png)

### Editing

If you wish to edit the database, you can do so by clicking one of the buttons in the row below the current list.
Clicking the edit button will fire up a dialog using which you can edit the properties (artist, album, title, type) of the songs in the currently marked directories.

![Edit dialog](https://people.ksp.sk/~matus/user_wiki_img/Edit_btn.png)
![Edit dialog](https://people.ksp.sk/~matus/user_wiki_img/edit_dialog.png)

Leaving any of the fields blank will cause that property to remain unchanged. Submit the changes using the *edit* button.

### Deleting

If, instead, you want to delete the songs in the currently marked directories, click the *delete* button. A dialog will pop up asking you a confirmation of the action.

![Delete button](https://people.ksp.sk/~matus/user_wiki_img/Delete_btn.png)
![Delete confirmation dialog](https://people.ksp.sk/~matus/user_wiki_img/confirm_dialog.png)

### Marking the items

Marking list items is possible in the marking mode, which can be toggled on and off by long-pressing any of the list items. If the marking mode is on, short taps on the items will toggle them marked/unmarked. All of the above-mentioned actions (edit, delete)

### Search by used chords

Clicking the **search** button enables you to filter the songs in the database by the chords that they use.

![Seach button](https://people.ksp.sk/~matus/user_wiki_img/Search_button.png)

A dialog is shown in which you can mark the chords that you want to enable. Clicking **Any chord** will allow all of the chords, clicking **Search** will filter the list of results in a way, that only songs that contain a subset of the allowed chords will be shown.

![Search dialog](https://people.ksp.sk/~matus/user_wiki_img/search_dialog.png)

### Adding songs

The **add** button provides you with a dialog in which you can pick a way of adding new songs into your database.

![Add button](https://people.ksp.sk/~matus/user_wiki_img/Add_btn.png)

As of now, there are two main ways: adding the song using the built-in editor, or scraping it from a supported web portal.
At the time of writing this, only one web portal is fully supported: [Ultimate Guitar](http://www.ultimate-guitar.com)

![Add dialog](https://people.ksp.sk/~matus/user_wiki_img/add_dialog.png)

Picking the supported portal option will launch a new activity in which you can search, view and download the songs from that portal.

### Ultimate Guitar scraper

On the top of the screen, you can select the Artist, Title and a type which you wish to search for on the website. Subsequently, hit the search button to perform the search. The search might take a while, depending on the speed of your connection and the amount of returned results. 

![Search UG button](https://people.ksp.sk/~matus/user_wiki_img/search_ug_btn.png)

You will be presented with a list of results for the search. If there were no results, the list will be empty.

![Result list](https://people.ksp.sk/~matus/user_wiki_img/search_results.png)

Actions performed on the list of results are similar to the ones in your already stored database (same way of marking and displaying).

In order to download the songs, simply mark them and press the **Save** button.

![Download Button](https://people.ksp.sk/~matus/user_wiki_img/save_ug_btn.png)

After exiting the scraper activity, you should be able to see the newly downloaded songs in your database.

### Song viewing

This activity is triggered when you click on the item in the structure tree that is not a directory or when clicking the item in the result list while performing web scraping.

The top bar contains control elements which enable you to:
* Autoscroll the song in case it doesn't fit inside the screen space
    * Use the scrollbar to set the speed of the autoscroll 
![AutoScrollbar](https://people.ksp.sk/~matus/user_wiki_img/autoscroll_bar)
    * Click the play/pause button to start/pause the autoscrolling 
![Play/Pause](https://people.ksp.sk/~matus/user_wiki_img/playpause.png)
* Transpose the chords up/down provided there are any in the song ![Transpose](https://people.ksp.sk/~matus/user_wiki_img/transposing.png)

The rest of the screen is taken by the song itself. You can scroll it manually and pinch-zoom it as you would do normally with other text in android OS.
If the song has chords in it, they will be different colour than the rest of the text.

![Songtext](https://people.ksp.sk/~matus/user_wiki_img/songtext.png)