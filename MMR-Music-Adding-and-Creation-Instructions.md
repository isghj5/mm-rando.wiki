MMR Sequence Music Creation Instructions  

Isghj - 2020-05-06  

Adding new music to MMR is now easy: just drag and drop zseq and mmrs music files into your resources/music folder and MMR will automatically find and use them. You do NOT need to unpack mmrs files, leave them intact.

Making new MMR music is much more involved: This is my attempt to document my own method, which might not be the most optimal, and in the future faster/easier methods might be available.  

A lot of info regarding zSequence and bank creation can be gleaned from this instruction video from Hylian Modders: https://www.youtube.com/watch?v=_DwqyDw6kHk  

As of Feb/2020 Majora's Mask's game engine can only play two kinds of music: streamed ADPCM music and sequenced zSequence(.zseq) files. Considering the entire n64 MM rom is only 32MB, and the average Bandcamp mp3 music album is larger than that, ADPCM is somewhere between MP3 and WAV, using WAV music is unacceptable (N64 emulators might take 256mb roms in theory, but most carts are locked to 64). zSequence is Nintendo's proprietary sequence format which is mostly compatible with MIDI, and one can be converted into the other with minimal data loss.  

The tool we use to convert MIDI to zSequence is seq64, a tool that lets us rip/inject sequence files from several N64 games, including Zelda64. seq64 also allows us to convert midi to zseq and visa versa, and the zseq files are usable by the randomizer.  

The basic workflow follows:  
1) Start by creating(or convert) a MIDI in a MIDI editor program  
 1a) add a loop point if it's not naturally looping  
2) import into seq64, finish looping  
3) inject into the MM rom to test/tweak,  
 3a) create a custom instrument set if needed, to match the sequence  
4) Save the file as a zseq 
5) package/name the file so that it is readable by the randomizer  

There are several limitations to converting MIDI music to Zelda64:  

Limited Instruments: As of Feb/2020 it is difficult to inject new instrument samples into Zelda64, possible but not easy, and not available in the randomizer. We are fundamentally limited by the available instruments already in the game, so no church organ (OOT castle but not in MM), no vibraphone, no panflute, no finger snapping or clapping percussion, ect. Sometimes you can find alternative instruments that still sound good, depends on the song. In my opinion, any song that relies on basic orchestrated instruments translates easier than atmospheric songs that relies on very specific tuned instrument samples to sound good.  

Limited Instrument channels: Seq64 will only read a total of 15 instrument channels from a midi, and if you have more in your midi will attempt to load the midi anyway and fail to tell you it dropped those instruments out of the file, so make sure you are under that threshold before importing.  

Limited Banks: Each sequence song used by the game is allowed to use one and only one instrument set, containing all the music instruments that song needs to play. The randomizer can now read custom instrument sets with songs, but it requires extra work, and because it overwrites the old instrument set, it introduces a compatibility issue. This is a hindrance because each bank only has 1-15 instruments, there are only 37 banks in total.  

You can identify what instruments exist in which bank by using DB's audiobank reference found here: https://sites.google.com/site/deathbasketslair/zelda/majoras-mask/instrument-lists   

Where the only issue is this page doesn't list the available percussion kit per bank. Through my own exploration I have concluded the following list.  

Percussion Sets (drum kit):  
  00 odd collection of sfx between A1 -> C3  
  03 Orchestra  
  04 Tambourine kit  
  05 Tambourine kit  
  06 Harps kit <sound same as Minigame kit>  
  07 ...  
  08 ...  
  09 Breman Mask kit <small range>  
  0a Minigame kit  
  0b Zora Hall kit   
  0c Zora Hall kit  
  0d ...  
  0e Gong and Chimes   
  0f not empty  
  10 ...  
  11 Orchestra  
  12 ...  
  13 Drum kit  
  14 ...  
  15 ...  
  16 ...  
  17 ...  
  18 unknown, no snare drumkit...?  
  19 Tambourine kit  
  1a ...  
  1b Kabuki chimes and taps  
  1c ...    
  1d ...  
  1e ...  
  1f ...  
  20 Drum kit alt (kick replacement)  
  21 Orchestra  
  22 ...  
  23 Orchestra  
  24 Drum kit alt (kick replacement)  
  25 Orchestra alt (snare replaced with unknown) huh? only 4 rather than 64 inst?  
  26 ...  
  27 ...  
  28 ...  

Here you can see which vanilla songs use these banks: https://sites.google.com/site/deathbasketslair/zelda/majoras-mask/instrument-sets-and-sequences

You will need the following: 
- a USA n64 MM rom, 
- a rom decompressor (ndec comes with sharpocarina), 
- a MM sound font (or N64-Tools to rip your own, and a soundfont editor to convert to sf2), 
- a midi editor (if it cannot add loop markers, you'll need a second one for that function), 
- seq64, 
- emulator/hardware that can play roms.
- if you need custom instrument sets, you need my audiobank ripper script (https://github.com/isghj5/mm_audiobank_ripper)

seq64 found here: https://github.com/sauraen/seq64

# Step 1: Converting/Creating MIDI

You need a midi editor or DAW that does the following:
1) Accept MIDI imports. Even if you only intend to create music from scratch, you might want to take tracks/samples for reference from already existing data to assist in creation.
2) Accurate MIDI export. Any editor that destroys/corrupts the midi data should be avoided (looking at you LMMS).
3) The ability to use SF2 Soundfonts for playback. The editor needs to let you preview what the music sounds like before you go through the effort of adding it to the game. This is a time saver, and priority for quality of life.
4) Easy modification of Automations. Automations are a MIDI feature defined as a track of events that describe changes to make to a single channel at a given time. For instance, you can lower or raise the volume of all notes one instrument makes by using the automation for volume, or change the speed of all instruments by using the automation for tempo. If modifying automations is tedious or difficult, it’s not worth using the software. This is MEGA important if you want to convert MIDI, rather than create from scratch, as most midi you will find are loaded with automations that you need to modify or erase. 
5) Allows you to listen to a reference copy/samples in a different music player (looking at you JACK). The ability to listen to reference music at the same time as your editor can play the song. This is extra important for music converting, especially because after working on one song for a long time can skew your "sense of smell" and prevent you from finding flaws with your music. This is probably not as big of an issue for you as it was for me, but JACK based DAW/Editors can mess with system audio, causing my music player to stop working so I had to juggle the two, not fun or worth it.  

I ended up using Fruity Loops Studio 12 because all the other programs I found were missing one or more requirements, but any editor that has the above should be fine. All of my examples of modifications will use FLS12 because it’s what I know, but I'm sure most MIDI software has similar features and can be used.  

In order to listen to a close approximation of what your midi will sound like, you need to find a Majora's mask sound font. You can find one created by DezZival on the Hylian Modding discord. You can rip them straight from the game with N64-Tools Soundbank tool... but those are incomplete. The envelopes are dropped for some instruments, and so you'll hear samples without their adjustments. This is good and bad, it allows you to tweak those samples in your DAW, but its more work and converting a DAW setting by hand in seq64 sucks. These tweaks are not small, glass pad sounds completely different with the effects placed on it by the two separate envelope in bank MM:0x16.  

### Beginning with midi Creation/tweaking/correction

Load your midi into your editor, and then assign each channel of your midi to a MM instrument. If you are converting music, this can be a guessing game with some instruments. Some MIDIs come with instrument names, some were auto-assigned and are wrong (eg if every instrument is some kind of piano: its wrong) and sometimes you will want to convert instruments that do not exist in MM, so you'll just have to try different instruments and see what works.   

**If converting music:** Some MIDIs will come with a lot of locking automations: often there is one pan automation at the very start of the song locking the instrument into using one pan. Sometimes there is one on volume too, even one on tempo. These one-off automations are not required for MM, and they get in the way of our ability to tweak the song while editing, so I often have to open each and every pan/volume per channel looking for these bastard automations and removing them, so I can actually change the pan and volume and listen to the differences. In FLS12, you can look at the automation for volume by either right clicking on the volume knob for that channel in the channel rack and selecting "Edit events", or opening the channel instrument panel and right clicking the volume knob there. It should open or swap the Events panel to the volume for the channel you want to look at. Similar steps will show you automation for pan (if it’s a thin green line: it’s a lock on center pan).  

**If converting music:** Some MIDIs were made using instruments with samples that had different tuning, as a result when you attempt to assign a MM instrument similar to what the midi wants, you'll find it plays at an octave too high or low. In FLS12 you can select all notes in piano roll (CTRL-A for all) and hit CTRL-"up arrow" to make all notes raise an octave, and lower is the down arrow. Sometimes you want to change the tuning anyway, piano and a few other instruments change their nature a bit as they drop octave, it can be weird hearing one note play in a different octave from the rest as it uses a different sample and sounds out of place.

**If converting music:** Some BGM MIDIs come with all variations of that BGM mixed into each other, (eg Luigi's mansion, where whistle, humming, exterior harp, and girl playing piano are all mixed in, or Banjo Tooie levels(40+ channels)) and the game chooses which to play by muting certain channels. You might not need these channels, and they can confuse you when those channels are used at different times, mixed they will be confusing.

**If converting music:** Some MIDIs will come with a gap at the front which needs to be removed. In FLS12 you can cut space from each channel by selecting the exact space in the piano roll by right-click-and-dragging from the start to the cut spot, and then hitting CTRL-Delete to cut that space. HOWEVER, this does NOT delete the automations, so you'll want to make sure you delete the same exact space from the automations for that track or you'll have pitch mods at the wrong spots, instruments fading too late, panning out of sync, ect. I wish I had a solution where you could cut the front from ALL of it, but I don't know how.

**If converting music:** A lot of MIDIs come with mixed percussion tracks that will match the percussion kit it was designed for, and does not match MM’s percussion kits. You will likely have to shift certain drums (up or down notes) to match the correct notes/samples needed to play those instruments, like moving crash several notes down, moving shaker up, and moving timpani/kick to match the tone. Sometimes these channels should be broken into separate pieces for volume adjustments (like MM’s shaker being too loud compared to other percussion) or pan adjustments (some songs require hats more in one ear than other, same with kick drum, can’t choose the pan of one drum unless they are on different channels, or you get crazy with the pan automations, but if its always one or the other, just separate them) You can easily select all notes that use the same key by selecting the key with the select tool in piano roll, rather than grouping by notes.

**If converting music:** A lot of midis will contain copied music, unrolled loops that are not necessary for majora mask to play the whole song. Leaving these in the song will not change how the song sounds in-game, but will result in a larger file, later down the road we might have space problems (although it is already believed by some that large files cause some issues). I typically cut these out to what I think is the smallest size needed, usually after shuffling the song all the way over to the left and cutting along the bar end, such that no notes are cut in half. Sometimes this is really easy and obvious, sometimes it's hard to find the right spot to cut, but if your song is still under 0x2500 without needing to do this, it might be more prudent to set that aside for later when this guide isn't necessary anymore. In FLS12 I cut by selecting the region based on the bar in piano roll, starting from the cut expanding far to the right, selecting a different channel and hitting delete should delete all notes after the cut for that one channel, continue for all channels. If midi doesn't shrink, there are hidden automations that linger that you will have to remove, often on pan/pitch or volume.

**If converting music:** some midi's will use really short notes under the assumption that the length of the instrument sample is static and cannot change, and only a sliver of a note is required in the original midi to play the whole note, but in MM, those notes are limited to the length of the note in the midi, so we need to extend the notes for it to sound good. Kick drum and Timpani are especially bad at this and often sound bad because they are cut off by sliver notes. With drums, its easy to select instrument by note and drag from the right to extend the size for all notes. Just make sure the magnet is set to the smallest increment because you want the control to set exact lengths. Unfortunately, sometimes this extends the drum length over the bar end and you need to extend the song a few bars or use a shortened note which sounds off.

**Warning:** FLS12 has an auto limiter, if you're having trouble hearing some instruments at max channel volume, it might be because the overall volume from too many instruments is loud enough to quiet the whole song, and it might not be that quiet in-game. If it is still too quiet in-game, you can instead lower the volume of every other instrument, and raise the master volume.

**Warning:** The sound font I use only has one version of some instruments, even though some audiobanks modify the envelope to change the sound (adding reverb for instance) and some instruments like the guitar have different tunings, where they are tuned one octave down or up (like bank 0x19). These should be kept in mind when using a sound font to hear what the song is supposed to sound like, might not sound the same in different banks.

Once your midi sounds good, and you're sure you have an audiobank it fits into, save and export the midi with changes. In FLS12 you have to convert the project for midi export, go to the top Tools->Macros->Prepare for MIDI Export. This will dump all soundbank info, but also channel number. You can set your instruments so that they will be properly assigned in seq64 later just add 1 to each instrument value compared to the bank reference (flute? 0? leave as 1. strings? a->10+1=11). FLS12 have a tendency to drop volume info from the channels to, unless you add automations back in where you removed them. CTRL-i auto sets a flat automation in the events window. If you set the master volume to 50%, you're automations will normally have good sound volume in MM as they do in FLS.

**Note:** Percussion kit for the audio bank is the last midi channel which is 127, or 0x7f in hex. 7F is what you want to use as the channel for percussion channels in seq64. FLS instrument assignments index start at 1, however, so you need to set them to 128 if your editor starts counting at 1 (midi standard) instead of 0 (programming/computer standard).

# Step 2: Looping
If your midi is naturally looping, where it goes back to the very start as soon as it finishes, you don't need to add a loop marker. If your midi has a separate introduction section that should not be looped, then we need to add a loop marker where the song continues after it reaches the end. You can identify where the song should loop in FLS12 finding the Piano roll view, right-click-dragging a red section (in the black bar at the top) between the end and your loop point to set a looping section in the piano roll, and listening to the roll cycle through the loop.
FLS12 doesn't have the option to add a loop point so I need a second midi editor to add a loop point, I use Sekaiju but Zoey uses AnvilStudio and its more advanced and better software for editing, but I find Sekaiju faster if using it for just adding loop markers. Open your midi in Sekaiju, right-click on the bar right above the bar count, where blue letters display the timing of the midi, and select "Insert Marker", add a name and make sure the timer is set to the exact location of where the song loop resets.

Note: MIDI timing index starts at 1, so very start of the song is 1:01, not 0:0, and if the bars are separated by fourths, then the 3/4th bar is actually 1:04 because we started at 1:01. Keep this in mind when setting the loop point.

# Step 3: Converting to zseq
Now it's time for seq64. This program is a bit unintuitive to use, there are a lot of features we don't need, so I'll explain the exact steps you need to take.
But first, if you intend to load the zseq into a game to make sure it sounds fine, which you should, you need to decompress your MM rom to 64MB or you cannot inject it with seq64.
There are several programs for decompressing OOT roms, but if you try to use them on MM some of them will fail. (one of them will make start button crash). The one I know works is NDEC.

On to seq64, you have to load a description file that contains all the details relevant to the type of rom you are using, in this case Majora's mask. This is an XML file that comes with the seq64 program and is located in the romdesc folder of your seq64 location. Load it with RomDesc->Load...
Now load your decompressed MM into the program with ROM->Load...
Switch to the Midi tab and import your midi with the purple Import MIDI button in the top left.
Switch to the Audioseq tab and you should see data in the middle under "Loaded Sequence" which means seq64 has already converted your midi to zSequence to the best of it's ability.
We need to do a few minor tweaks here though, If you didn't assign instruments at midi export, you will need to assign them now. Select the first Chn item in the Loaded Sequence window and on the right a list of commands should show, one of these is the instrument command, select it with your mouse and in the bottom right of the page you should see a Value: text box. Insert the hex value of the instrument in the audio bank you are using here. Do this for every Chn section in the loaded sequence. There will be two copies if you added a loop marker, sucks I know.

If your song is not naturally looping, and you added a loop marker, you need to align this marker in the zSequence header. In the Loaded Sequence window, select the Seq section, which is the header, on the right you should see two sections of "Absolute Chn Ptr commands". You should also see a "Branch Abs Always" command toward the bottom of the header. You need to change the value of the branch to the first command of the second section of absolute Chn Ptrs in order for the song to branch to that location, where it’s normally set to the address of the first section, which loops the whole song. 
If your song does not end at the end of a MIDI bar, Majora’s mask will try to play the whole bar and there will be a gap at the end of your song, which is especially bad if you want your song to loop. You will need to shorten the song by changing the song length. In the Sequence Header section, you should see at least one "Timestamp" command near the bottom, right before the "Branch Abs Always" This describes the gap between the last big marker and the end of the song, and if you shorten it you will shorten the song. How much needs to be removed depends on where the song ends relative to the bar, I think 0x160 is one bar length, but not always, you might have to play with it a bit.
Now that instrument channels have been assigned and the song has been looped, we need to test it in-game. Switch to the Files tab at the top. In the top left under "Known Files", select the "Audioseq Index" file and you will see every song in the game in order. 

For testing, if your song is short enough, we can use the title screen song slot, which plays when the player starts the game but does not hit start, and we see link lounging around clock town. This song is slot 0x75. However this titlescreen cutscene has a limited length, it auto stops after it shows the game icon in front of the moon, if you need to test a longer loop, use 0x18 which is the fairy fountain, but is also used for the file select screen, the second fastest music screen to reach, and which has no loop limit, you can keep listening to any song there forever.
Save the sequence to the slot by selecting the entry on the left and hitting the purple "save sequence" button, and then you need to change the bank pointer for that sequence, so that it plays the right instruments. This is done by selecting the bank in the bottom right of the window. Saving the sequence only saves the sequence to the audioseq file in ram, it has not be saved to the rom yet, you need to now save the whole rom under ROM->Save
If your music is large it might not fit in these slots, as they are compacted, you can only fit a smaller song into a slot, not larger. You can un-compact the Audioseq to allow for bigger songs to be placed into these testing slots by nulling several songs and then using the "Destroy/Pointerize" then "Compact" and "Make Room" features in the bottom left which frees up space. In my testing rom, I typically delete the credits music, those are fairly large and we never get further than day 1 in a test rom anyway.
If you did everything right, you should be able to load your audio testing rom in any emulator of your choice and it should play the music where you put it (don't touch anything and titlescreen will play, hit A twice for file select)

## Step 3a: Creating a custom instrument set

Seq64 lets us create custom instrument sets, although there is a restriction: Nobody has successfully managed to ADD instrument sets to Majora mask. Instead we must stuff existing instrument sets with more instruments.

Fine Details: In order to increase the size of the instrument set count, we need to increase the size of the table that keeps track of them, the audiobank index table. This table points at each specific instrument set, and the size of the table is hard coded for the vanilla set. The table cannot grow where it sits on the rom, because the region is packed. My attempts to move the file to a different location all end in redline (crash) and I haven't figured out why and haven't found anyone else who has managed to do it successfully. For now, this is a dead-end.

The majority of Majora's Mask instrument sets are half empty or worse, the largest instrument set used by any song in the game only contains 15 instruments and 6 drums, most however don't even approach 10. This is good though, beacuse we can add instruments to these skeleton sets and replace them with a slightly bigger set that DOES have the instruments we need.

You have to make a decision on which instrument set you want to replace to build one your song requires. If your song requires percussion, you probably want to start there, as there are only so many instrument sets that don't already have percussion, you'll want to keep in mind that limit. If you want to stuff a new percussion into a bank that previously did not have any, it will be easier to clear out regular instruments out of a bank that has the percussion you want, then to add each individual drum from the drum kit to your chosen bank. I recommend clearing all instruments out of a bank for each percussion, then saving that so you have less work to do per instrument set.

### General bank stuffing rules

1) All banks must be designed in such a way that any song that used the original bank can keep using your stuffed version. This means no instrument removal or replacement, and try not to tweak the instrument envelopes (if its a slot that barely gets used by one rare/shortly heard vanilla song this rule can be bent)

2) Songs that only need one instrument can stuff an extra instrument into almost any bank, but songs that need +12 instruments can only use maybe 3 banks total. Therefore, songs that require few instruments should self restrict themselves to banks with fewer available slots to save the limited big banks for songs that need them.

3) Songs that do not require percussion, only regular instruments, can go in any bank with enough free instrument slots (+30), but banks that require percussion kits are more limited (17). Therefore, songs that do not require percussion kits should self restrict themselves to banks that have less useful percussion sets first.

4) I avoid filling banks to the brim, all 15 instruments and a kit, because (while I have no evidence) I believe having each song and fanfare using different and full banks causes issues with the sound engine. In vanilla MM often the combat music and the BGM use the same instrument set, needing to load two separate sets might require more ram, and might be the cause of BGM death.

Logically what follows from the above is that I never use 28, which is the only completely empty slot with no perc or instruments we need to worry about, because its unused by the game at all, left over from development. Likewise, 22 should be avoided unless you need > 13 instruments, as those are the only two banks that offer so many instruments, any song that needs those will be stuck with only those two slots, while your song probably has more options.

### Stuff-able banks sorted by percussion and slot

Weird percussion set banks: (useless/rare perc kits, for music that doesn't need one)  
06: 3 slots + string + harp + pizz + glock  
09: 7 slots + string + pizz + glock + harp   
0F: 8 slots + string + harp + trumpet + trombone  
0C: 9 slots + guitar + accordion + bass + t2  
0E: 9 slots + string + flute + dulcimer  
0A: 10 slots + accordion + glock + flute  
1B: 11 slots  
0B: 12 slots + guitar   
18: 14 slots  

Drum kit with "kick drum":  
24: 2 slots + flute + bass + trumpet + guitar + piano + accordion + string (overused)   
20: 7 slots + bass + guitar + glock    

Drum kit with "bass drum":  
13: 2 slots + bass + guitar    

Orchestra Kit:  
03: FULL  
21: FULL  
23: 1 slot (lets not)  
25: 2 slots + flute + guitar + accordion + string + fchoir + harp  
11: 2 slots + string + guitar + piano + t2 + accordion  

Tambourine and drum sets:  
19: 1 slots (just no, don't bother)   
05: 7 slots  
04: 10 slots  

Because there are only 2 Tambourine sets that can be stuffed, they get overused, I think those two are the most stuffed sets in my conversions, pick at least one set without a percussion kit and add tamb to it as a backup to avoid starvation.

instrument sets without a percussion kit:     
07: 5 slots + string  
15: 5 slots + fchoir  
17: 5 slots + piano  
1E: 6 slots + flute + piano   
16: 7 slots  
08: 8 slots + bass + guitar  
1C: 8 slots + 4  
10: 9 slots + 4 common  
14: 9 slots  
27: 9 slots + accordion  
1F: 9 spaces + accordion  
1D: 10 spaces + strings + bass  
26: 10 spaces  
1A: 11 spaces  
0D: 12 spaces + dulcimer  
22: 14 slots + flute  
28: 15 all open  

### Custom Bank Creation instructions

Open seq64, rom and romdesc.

To remove instruments from a bank (to make a percussion base set) switch to the files tab, select Audiobank Index in the top left, scroll on the left to the bank you want, then hit "Load bank" in the bottom left to load the bank into seq64's audiobank tab, switch to that tab. The top right corner is the loaded bank's file system, you want to remove all information about the instruments from the bank, but not the drums. Except for items marked "abdrumlist", delete all items in /instruments/, /envelopes/, /samples/, /aladpcmbooks/, and /aladpcmloops/, then save as a xml.

To make your percussion only set compatible with the set you want to replace, find the set you want to replace in the bottom left corner of the Audiobank tab, clicking on it should load instruments in the Instruments table. Load all instruments from the bank you want to replace by selecting them with mouse and hitting "Import" to their right. Almost everything about that instrument will be transferred over from the vanilla audiobank, except one thing: the index. You'll have to manually re-align which instrument goes into which instrument set instrument slot by visiting /abbank/instlist/ and changing the pointers in the bank to match the instruments in /instruments/ in the same order as the original set. If your instlist only has one value, duplicate it until you have enough.

At this point your bank should have percussion you want, and the old instruments from the old instrument set. You can now do the same thing with the instruments you need that the old set did not already have. Once finished, inject it into your testing rom and test with the sequence file. (I typically copy the smallest flute only bank into a large bank that doesn't have unique instruments, like 0x25 to make space to make one large slot for injecting) To extract the instrument set to pack along with your sequence use the ripper script on the rom you injected into.

**WARNING: **if you need more space for a custom instrument set, seq64's compress/make space is a bit finicky for banks, and can cause all audio to stop working in a rom. The reason why is not clear.

To extract your instrument set from your test rom, use the mm_audiobank_ripper script on your test rom, it should export all modified instrument sets to a new folder.

## Troubleshooting songs:

If all the instruments are wrong, you forgot to set the correct bank, go back to seq64(files tab) and set the bank (bottom right) and save the rom again. If one instrument is wrong, that instrument is set wrong and you must return to the Audioseq tab->Chn section->Instrument, save sequence again, then rom. 

If the instruments sound only a little off, like extra reverb, there was a flaw in your soundfont when you designed the midi. If your sequence uses vanilla banks, not much you can do from this side, tweak your soundfont so that it matches more closely. If you're using a non-vanilla instrument set, open the bank in the Audiobank tab of seq64 and modify settings in the envelopes folder.

If only a few instruments are miscalibrated, make sure your midi only uses 15 or fewer channels, MM cannot handle more than that. If only one is wrong, maybe you misclicked, check that the wrong instrument(s) values are correct in the relevant channel headers.

If some instruments are too loud, you need to go back to the Audioseq tab and lower the volume per instrument channel by Selecting the relevant Chn section, and looking for the Chan Volume value and increasing or decreasing the value. Don't forget the loop copy of that instrument.

If all instruments are too loud, and you want to decrease all volumes at the same rate, you can lower master volume in the Seq header under Audioseq->Seq header->Master Volume.

If the instruments change after the first or second loop, you forgot to set the instruments for the second chn set in seq64. Go back and make sure each instrument is the same in both sets of instruments. You could also delete the instrument command in those later channels, its technically optional, seq64 just decided to include it automatically.

If the instruments die off slowly as the song continues... this is a bug I haven't figured out, its only happened a few times and I can't really offer a solution, contact me in the discord.

If some notes from certain channels are missing, and those channels are using more than 5 notes at the same time, that's because there is a 5 note max limit per channel, if you still have channels available you can move some notes to a new channel to work around this.

# Step 4/5: Saving and file packing

Once everything sounds good, you can save your file as zseq in the Audioseq tab, under "Save Raw". ~If you want this music to work on N64 hardware, or in PJ64 2.X, or want to give this music for other people to use, the length of the sequence file must be aligned to 16 bytes. You can load the file into any hex editor and add zeros to the end to fix this issue, otherwise the music can cause your game to outright crash or the music will slowly die the longer you play it until no sound works at all. I pad my files using a free windows hexeditor HxD which by default shows the file width to 16bytes, just scroll to the end of the file and add zeros until it aligns with the right side. If this music is for you only, and you play with a mupen emulator, you can skip this, since mupen doesn't care about hardware compatibility.~ This is no longer necessary, as of 1.11.0.7, the rando now auto-pads the files for you if the files aren't already padded.

To play in the randomizer there are three options: 

1) make a new zip archive containing a file called "categories.txt" that contains your categories separated by '-' or ','. Rename your zseq file to the instrument set it uses (if it uses instrument set 0x03 rename it to 03.zseq), and add to the archive. If your song requires a custom instrument set, include both the bank and the bank's metadata with the instrument set number as the filename: INSTRUMENTSET.zbank where INSTRUMENTSET is the set number your custom set replaces, and matches the sequence filename. Change the name of the archive to FILENAME.mmrs and place the file in your randomizer music folder. FILENAME can be whatever you want.
2) if your sequence uses a vanilla bank, you can also just rename your file FILENAME_INSTSET_CATEGORIES.zseq and the rando will find them, but this is a bit uglier than the mmrs solution (also the project leader specifically requested we find an alternative, but never forced us to move, so this might not be an option one day)
3) (not recommended) add your music to the Resources/music folder without the file extension, then add the file to the Utils/SEQS.txt file using the following format (vanilla instrument sets only)  

songname  
categories  
instrumentset  

such as:
sm64-lll
1,3
1f

This will only work for you though, you won't be able to share it with others without them also adding the entry to their SEQS.txt file.

Categories describe which places your music can show up here is the list we have (Feb/2020):  
 0 = Field  
 1 = Towns  
 2 = Dungeon  
 3 = Indoors  
 4 = Minigame  
 5 = Action Cutscenes/Events (aliens, sharp, etc.)  
 6 = Calm Cutscenes/Events, Character Themes (Keaton, File Select, Song of Healing CS, etc.)  
 7 = Boss Fight  
 8 = Item Get, Minigame Win, Soaring CS  
 9 = Game Over  
10 = Area Clear  
16 = Special (Just Ending CS and Title Screen)  
thanks to darkychao for gathering this for us, since DB didn't write it down  

E.g. if you made music that you want to play in the field or a dungeon, and it uses bank 18, create an archive:  

MY-MUSIC.zip  
- categories.txt = 0,2 (in this example)  
- 18.zseq  

If you need custom instrument set, just name the bank and metadata same as the sequence  

MY-MUSIC.zip  
- categories.txt = 0,2 (in this example)
- 18.zseq
- 18.zbank             
- 18.bankmeta         

If you need a custom instrument set, and you want to decrease chances the bank you need is already taken, you can add redundant seq/bank combos together into one file, increasing likelihood of finding a free instrument set slot.  

MY-MUSIC.zip
- categories.txt = 0,2 (in this example)
- 18.zseq
- 18.zbank             
- 18.bankmeta       
- a.zseq        (optional)
- a.zbank       (optional)
- a.bankmeta    (optional)
- 2.zseq        (optional)
- 2.zbank       (optional)
- 2.bankmeta    (optional)
- ...         

then rename your MY-MUSIC.zip it to MY-MUSIC.mmrs for the randomizer to use it, where the filename can be anything.  

(you can tell windows that 7z can open mmrs files and 7z can auto detect its a zip even after being renamed)  

If you have questions or need help visit #help or #music-customization in the MMR discord: https://discord.gg/8qbreUM  