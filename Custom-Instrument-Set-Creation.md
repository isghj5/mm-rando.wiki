MMR Custom Instrument Set Creation

Isghj - 2020-05-27  

So you wanted to convert or create a song, but it need a Banjo, but then you looked at the list of instruments available in vanilla instrument sets and realized banjo is only available in two small sets and you can't make your song work with them. Or Sitar. Or Steel drums. Or some other rarely used instrument in MM. You need to make your own custom instrument set for your song to use, but its not that hard.

This guide will attempt to explain/summarize the process of making a custom instrument set for your songs to use in Majora's Mask Randomizer.

A lot of info regarding zSequence and bank creation can be gleaned from this instruction video from Hylian Modders: https://www.youtube.com/watch?v=_DwqyDw6kHk  

The tool we use to convert MIDI to zSequence is seq64, a tool that lets us rip/inject sequence files from several N64 games, including Zelda64. seq64 also allows us to convert midi to zseq and visa versa, and the zseq files are usable by the randomizer.  

seq64 found here: https://github.com/sauraen/seq64

We need a more updated Romdesc because it includes information about the instrument sets. /zel/ on the HM discord added most of them, I added banks 0x26-28 and some of 00 and 02, also fixed a few minor issues

Updated RomDesc: https://mega.nz/file/3K5mmara

While a test rom is kinda optional for song creation that uses vanilla banks, you will NEED a test rom for custom instrument set creation, not just because its more likely to need tweaking, but because my script reads the bank data from a rom. We do NOT have a way to convert the bank xml to binary outside of my script reading it from the rom.

To make a test rom, you need to decompress your regular majora rom (Seq64 doesn't come with a yaz0 decoder) to make a decompressed rom from your current rom download nDEC below. nDEC is a command line program, you need to run it as a command in a terminal with "./ndec.exe *path to/your mm rom*.z64 majora_decompressed.z64 \clean". Alternatively, you can move your rom to the same folder, rename it to "input.z64" and double click the bat file that comes with ndec.

nDEC: https://mega.nz/file/2CxVmJSJ

Assuming you have already made sure your song needs a custom instrument set and cannot use a vanilla set, The basic workflow for creating a song that requires custom instrument sets:
1) Gather a list of instruments your song requires
2) Look for a vanilla instrument set that is empty enough to add some instruments to meet your requirements
3) Create this set in seq64, and inject into your test rom
4) Modify your midi to use the instruments of your new bank
5) Import your MIDI into seq64 and inject into a test rom
6) test the rom to make sure everything sounds good
7) Rip the sequence and bank data from the rom with my bank ripper script
8) Make categories txt, Pack with bank and sequence into MMRS

## Step 1: Gathering a list of instruments your song needs

Your song should NEVER need more than 15 instruments because it can only have 15 channels and each channel can only have 1 instrument in MM (I know SNES and Genesis used to swap instruments in a channel mid-song but this is much harder to do in MM, and so far every song I've found that needs that much instrument variety is too big to fit anyway)


## Step 2: Looking for a good candidate replacement set

You can identify what instruments exist in which bank by using DB's audiobank reference found here: https://sites.google.com/site/deathbasketslair/zelda/majoras-mask/instrument-lists   

Where the only issue is this page doesn't list the available percussion kit per bank. Through my own exploration I have concluded the following list.  

Percussion Sets :  
  (I did not name these, these are names found already in popular soundfonts)   
  00: Odd collection of sfx between A1 -> C3    
  03: Orchestra kit   
  04: Tambourine kit   
  05: Tambourine kit   
  06: Orchestra kit   
  07: ...  
  08: ...  
  09: Orchestra kit (shorter range?)   
  0A: Orchestra kit   
  0B: Conga kit   
  0C: Conga kit   
  0D: ...  
  0E: Chimes/Gong
  0F: Orchestra kit   
  10: ...  
  11: Orchestra kit    
  12: ...  
  13: Drum kit  
  14: ...  
  15: ...  
  16: ...  
  17: ...  
  18: Orchestra kit   
  19: Tambourine kit   
  1a: ...  
  1b: Orchestra kit   
  1c: ...    
  1d: ...  
  1e: ...  
  1f: ...  
  20: Drum kit alt (kick replacement)   
  21: Orchestra   
  22: ...  
  23: Orchestra  
  24: Drum kit alt (kick replacement)  
  25: Orchestra alt (snare replaced with unknown) 
  26: ...  
  27: ...  
  28: ...  

For Orchestral Kit (most common percussion kit used in the game, like 0x03):
* G4 and higher is Timpani
* G3+ is Crash
* D3+ is Acoustic snare 
* Bottom is a similar bass drum to Tijo's drum

For Drum kit alt used in 0x13
* Ride Cymbal: A#3 and North  
* Hi Hat: G#3 and A3  
* Snare: D#3 to G2  
* Shaker: D3 and C#3  
* Acoustic Bass Drum: C3 and South  

Tijo's Drums (Called Drum kit in some Soundfonts) is almost identical to Drum kit alt except the bass drum is not acoustic (0x13).

For Conga kit (used in Zora Hall 0x0B):
* A6 and north is a fast shaker
* D5+ is slap
* G3+ is a hollow sort of drum (softer)
* Bottom is a deep and rough drum

For Tambourine kit (used in clocktown 0x19):
* The top two are hard to separate, the very top is a sort of tap, E3 is a edge on Tambourine hit
* D4 and above is Tambourine 
* C4/C#4 are Snare
* Bottom is an unknown drum, starting drum of CTD1 theme

For Chimes/Gong there are only those two instruments, separated at F4/G4 (0x0E)

The wave instruments seem to be static across all instrument sets.

Seq64 lets us create custom instrument sets, although there is a restriction: Nobody has successfully managed to ADD instrument sets to Majora's mask. Instead we must stuff existing instrument sets with more instruments.

Fine Details: In order to increase the size of the instrument set count, we need to increase the size of the table that keeps track of them, the audiobank index table. This table points at each specific instrument set, and the size of the table is hard coded for the vanilla set. The table cannot grow where it sits on the rom, because the region is packed. My attempts to move the file to a different location all end in redline (crash) and I haven't figured out why and haven't found anyone else who has managed to do it successfully. For now, this is a dead-end.

So we can't increase the number of instrument sets, but the majority of Majora's Mask instrument sets are half empty or worse, the largest instrument set used by any song in the game only contains 15 instruments and 6 drums, most however don't even approach 10. This is good though, because we can add instruments to these skeleton sets and replace them with a slightly bigger set that DOES have the instruments we need.

[[images/audiobank_stuffing.jpg]]

### General bank stuffing rules

1) All banks must be designed in such a way that any song that used the original bank can keep using your stuffed version. This means no instrument removal or replacement, and try not to tweak the instrument envelopes (if its a slot that barely gets used by one rare/shortly heard vanilla song this rule can be bent)

2) Songs that only need one instrument can stuff an extra instrument into almost any bank, but songs that need +12 instruments can only use maybe 3 banks total. Therefore, songs that require few instruments should self restrict themselves to banks with fewer available slots to save the limited big banks for songs that need them.

3) Songs that do not require percussion, only regular instruments, can go in any bank with enough free instrument slots (+30), but banks that require percussion kits are more limited (17). Therefore, songs that do not require percussion kits should self restrict themselves to banks that have less useful percussion sets first.

4) I avoid filling banks to the brim, all 15 instruments and a kit, because (while I have no evidence) I believe having each song and fanfare using different and full banks causes issues with the sound engine. In vanilla MM often the combat music and the BGM use the same instrument set, needing to load two separate sets might require more ram, and might be the cause of BGM death.

Logically what follows from the above is that I never use 28, which is the only completely empty slot with no percussion or instruments we need to worry about, because its unused by the game at all, left over from development. Likewise, 22 should be avoided unless you need > 13 instruments, as those are the only two banks that offer so many instruments, any song that needs those will be stuck with only those two slots, while your song probably has more options.

### Stuff-able banks sorted by percussion and slot

Weird percussion set banks: (useless/rare perc kits, for music that doesn't need one)  
0C: 9 slots + guitar + accordion + bass + t2  
0E: 9 slots + string + flute + dulcimer  
0B: 12 slots + guitar   

Orchestra Kit:  
03: FULL  
21: FULL  
23: 1 slot (lets not)  
25: 2 slots + flute + guitar + accordion + string + fchoir + harp  
11: 2 slots + string + guitar + piano + t2 + accordion  
06: 3 slots + string + harp + pizz + glock  
09: 7 slots + string + pizz + glock + harp   
0F: 8 slots + string + harp + trumpet + trombone   
1B: 11 slots  
0A: 10 slots + accordion + glock + flute  
18: 14 slots  

Drum kit with "kick drum":  
24: 2 slots + flute + bass + trumpet + guitar + piano + accordion + string (overused)   
20: 7 slots + bass + guitar + glock    

Drum kit with "bass drum":  
13: 2 slots + bass + guitar    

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
1C: 8 slots + string + flute + dulcimer + oboe   
10: 9 slots + string  + harp + oboe   
14: 9 slots  
27: 9 slots + accordion  
1F: 9 spaces + accordion  
1D: 10 spaces + strings + bass  
26: 10 spaces  
1A: 11 spaces  
0D: 12 spaces + dulcimer  
22: 14 slots + flute  
28: 15 all open 

## Step 3) Creating a custom instrument set in seq64

Generally you either create a template with just percussion first, then add instruments back, or start with a set that has the percussion you want, load a working copy of it, and add more instruments.

### Loading a bank into the working tab

To edit a bank, we load the bank from rom into a workspace tab where we can modify it separate from the rom until its ready to be re-written. In the Files Tab, select "Audiobank Index" in the top left, scroll on the left to the bank you want, then hit "Load Bank" in the bottom left to load the bank into seq64's Audiobank tab. You can now edit the bank in the Audiobank tab.

[[images/load_bank_from_rom.jpg]]

The "Save Bank" button will similarly save the contents of the Audiobank tab into the slot selected.

(I call them instrument sets because that's what they are in a general vocabulary, but seq64 calls them banks, even thought that could refer to the soundbank and is confusing)

### Adding instruments to an Instrument set

In the Audiobank tab, in the bottom left corner is a instrument set library, these are loaded from the game. Select a Vanilla Instrument set that has the instrument you want in your new Custom Instrument Set, and select it. The List of Instruments to the right should populate with instrument names. To add one of these to your instrument set, select one with your mouse and hit the import button to the right, and all of the instruments samples, envelopes, and adpcm data should be transferred over automatically. 

[[images/add_instrument_from_rom.jpg]]

If you don't see instrument names in the Instruments field, it's because your romdesc is out of date. /zel/ on the HM discord updated his romdesc and I updated it a bit more found here: https://mega.nz/file/3K5mmara#6bvOh_PGJmZRHsO626Y45tuhy9qUhPOr7-7QgvFeU9U

However the instrument still needs to be assigned a instrument channel slot. Instrument channel slots are modifiable in the Loaded bank file system in the upper right of the tab. navigate from the top to /abbank/ then /abbank/instlist/, there should be a list of instrument set slots here. Your newest instrument should be the last number in the list of instruments, to assign it to a slot, select the slot with your mouse and change the value in the "Index" box on the right.

[[images/set_instrument_value.jpg]]

**WARNING**: Do **NOT** leave a slot pointed at an instrument that does not exist, if a slot needs to be empty set it to -1, not 0 and not randomly at nothing. You can point a unused slot at a real instrument redundantly, though.

If all slots are already populated, you will have to duplicate one with the duplicate button to make a new slot.

[[images/create_new_slots.jpg]]

**WARNING**:Do **NOT** fill slot 9, this is a cursed slot you will regret it.

**WARNING**:Do **NOT** fill more than 15 slots (higher than instlist[15]) it will often fail.

**WARNING**: The Instrument names in this Audiobank Library are loaded from the RomDesc XML and are assumed vanilla, they are NOT checked for accuracy by seq64 in realtime, if you overwrote a bank these values will not update, don't accidentally use a modified bank's instruments they will be wrong.

### Removing content from an Instrument set

Once loaded to the Audiobank tab, the Filesystem shows you all the data in the instrument set. To remove an instrument, remove all instances with the same name in /instruments/, /envelopes/, /samples/, /aladpcmbooks/, and /aladpcmloops/ with the DEL button on the right. If you don't delete all parts of an instrument, leaving something behind like a sample, the instrument set will be bloated with data that isn't used, if you leave an envelope it can be confusing when two instruments use the same envelope.

[[images/delete_an_instrument.jpg]]

To remove instruments from a bank (to make a percussion base set) switch to the files tab, select Audiobank Index in the top left, scroll on the left to the bank you want, then hit "Load bank" in the bottom left to load the bank into seq64's audiobank tab, switch to that tab. The top right corner is the loaded bank's file system, you want to remove all information about the instruments from the bank, but not the drums. Except for items marked "abdrumlist", delete all items in /instruments/, /envelopes/, /samples/, /aladpcmbooks/, and /aladpcmloops/, then save as a xml.

I've already created xml templates that only have percussion kits for the 4 most useful percussion kits, I'll link them here, but the instructions can be used to ripp the rest of the percussion kits as needed.

4 most common percussion sets in otherwise empty instrument sets: https://mega.nz/file/HLpCBS4S

To make your percussion only set compatible with the set you want to replace, find the set you want to replace in the bottom left corner of the Audiobank tab, clicking on it should load instruments in the Instruments table. Load all instruments from the bank you want to replace by selecting them with mouse and hitting "Import" to their right. Almost everything about that instrument will be transferred over from the vanilla audiobank, except one thing: the index. You'll have to manually re-align which instrument goes into which instrument set instrument slot by visiting /abbank/instlist/ and changing the pointers in the bank to match the instruments in /instruments/ in the same order as the original set. If your instlist only has one value, duplicate it until you have enough.

[[images/audiobank_from_percussion_base.jpg]]

At this point your bank should have percussion you want, and the old instruments from the old instrument set. You can now add the new instruments you want by doing the same thing with the instruments you need that the old set did not already have. Once finished, inject it into your testing rom and test with the sequence file. 

**WARNING:** if you need more space for a custom instrument set, seq64's compress/make space is a bit finicky for banks, and can cause all audio to stop working in a rom. The reason why is not clear. I generally only use slot 3 which is one of the largest bank slots, reducing the need to make resize.

To extract your instrument set from your test rom, use the mm_audiobank_ripper script on your test rom, it should export all modified instrument sets to a new folder.

## Step 4: Modify your midi to use the instruments of your new bank  

This kinda depends on your MIDI editor, in FLS you want to use the midi export macro first (Tools->Macros->Prepare for midi export) which drops all of your instrument info, setting all of your instrument channels to use instrument 1. Now you can change those values to match your new instrument set (remember seq64 starts at 0 and FLS starts at 1, so add 1 to any instrument value from seq64 to the FLS value) and export midi.

Also don't forget to loop if your song needs it, same as the regular vanilla instrument set tutorial.

## Step 5: Import your MIDI into seq64 and inject into a test rom  

Same as the regular vanilla instrument set tutorial: Switch to the MIDI tab, import your MIDI with the import midi button and set the loop branch and song length if necessary.

## Step 6: Test the rom to make sure everything sounds good

After injecting the bank into a bank slot, injecting zseq into a sequence slot, pointing the sequence slot's instrument set at the new custom set you made, save the rom. You should now be able to load the rom into a emulator to listen to it and make sure nothing is broken.

Saving a bank to a rom is no different from injecting a zseq: In the Files Tab, select Audiobank Index, which should populate the banks in the list, select the one you want to overwrite with your mouse and hit the Save Bank button near the bottom.

[[images/save_instrumentset_to_rom.jpg]]

## Step 7: Rip the sequence and bank data from the rom with my bank ripper script

You can get my bank ripper script from here: https://github.com/isghj5/mm_audiobank_ripper

It should be fairly straight forward to use:  
1) install python 3.X if you don't have it installed already   
2) drag your test rom onto the DropYourRomHere.bat or onto the exe.  

The script should export any modified sequences and banks from the test rom and place them into a new folder based on the date. There is a minor issue: if the rom is too far away from the script in the file system, it won't work (windows pathing issues) just move the rom to the same folder first.

## Step 8: Saving and file packing

As of April 2020, MMR uses a new file called MMRS to combine the sequence and bank objects into one file for ease of sharing, and organization.

Each MMRS file is just a zip with your files slightly renamed and placed inside of it with a categories.txt file that contains the categories your song has to help MMR place it in the right sequence slots.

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

For songs with custom instrument sets, just name the bank and metadata same as the sequence and place all three in the file with the categories.txt

MY-MUSIC.zip  
- categories.txt = 0,2 (in this example)
- 18.zseq
- 18.zbank             
- 18.bankmeta         

If you want to decrease chances the bank you need is already taken, you can add redundant seq/bank combos together into one file, increasing likelihood of finding a free instrument set slot.  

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

Then rename your MY-MUSIC.zip to MY-MUSIC.mmrs for the randomizer to use it, where the filename can be anything.  

[[images/mmrs_example.jpg]]

(you can tell windows that 7z can open mmrs files and 7z can auto detect its a zip even after being renamed)  

If you have questions or need help visit #help or #music-customization in the MMR discord: https://discord.gg/8qbreUM  

[![MMR Discord link](images/discord_fake_image.jpg)](https://discord.gg/8qbreUM) 