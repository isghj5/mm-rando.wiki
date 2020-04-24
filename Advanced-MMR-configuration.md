Majora's Mask Randomizer's randomized music is fairly configurable, it just doesn't have a good user interface.

Adding and removing available music from the pool of songs is as simple as dropping, or deleting, new music into MMR/Resources/music folder.  

As of 1.11.0.7 there are more available options, however. MMR will read a custom SEQS.txt file from the Resources/music folder and use that instead of the internal version if it finds it when you randomize a seed.  

The SEQS.txt file contains metadata for every song slot the rando modifies, and contains metadata for songs that come with the randomizer. This data is in text format, one data entry per line of text as follows:  

song-slot-name                  # a name for the song or songslot  
categories,separated,by,comma   # this is the categories rando uses to try to keep songs contextually relevant  
instrument-set-number-in-hex    # this is the set of instruments the song uses to play the sequence of notes  
songslot-index-value            # this is where the songslot exists in the vanilla game's list of songs   
no-recycle-optional-setting     # if this is set, the song slot is used but the song is discarded and not reused  

Instrument set defines what the song needs to play with, but the slot will use whatever instrument set is required by the replacement song once randomized.  

example: MMR's current piratefortress entry  
mm-piratefortress    
2,0  
3  
14  

The name is "mm-piratefortress" because it's background music in the pirate's fortress. The categories are 0 and 2, being outdoor music and dungeon music. The instrument set is 0x3, the main orchestra set of instruments used by much of MM, and needed for this one song. The song slot 0x14 is where this song exists in the list of songs.

## Changing a category of a songslot  
Changing the category of a song is easy, just add/remove or categories on the categories line of a songslot entry  

example: you want to cave music to be randomized with indoor music instead of dungeon music  
mm-caves  
2                       <--- change this to 3 which is indoor music, or add ,3 if you want both  
1a  
3b  

Categories MMR uses:  
0 = Field  
1 = Town  
2 = Dungeon  
3 = Indoor  
4 = Minigame  
5 = Action Cutscenes (Aliens, Sharp)  
6 = Calm Cutscenes, Character Themes (Keaton, File Select)  
7 = Boss Fight  
8 = Item Get, Minigame Win, Soaring  
9 = Game Over  
10 = Area Clear  
16 = Special (Title Screen, Ending)  

### WARNING:
do NOT miscategorize a looping BGM as a fanfare, it will cause doggy race track to soft lock

## Changing categories of a third party song  
zseq and mmrs files have catgories in metadata inside of the file, these can be changed by you without too much effort.

zseq files need to have the metadata in the filename itself, it's the list of numbers separated by dashes at the end of the filename.    
example:  
oos-dancingdragon_24_1-2-3-4-6.zseq  
------------------------^ ^ ^ ^ ^   
1,2,3,4,6 are the categories of this file, changing the numbers in the filename changes the categories used by MMR.  

mmrs files are just zip files, inside of each of them is a categories.txt file that contains a list of categories, simply open the mmrs as a zip file (7z can do this automatically, other software might need you to rename the file first), extract the categories.txt, change categories in the file, and re-inject the next categories.txt to match what you want the song to have. 

## Removing a songslot from randomization:
To stop a songslot from being randomized by rando, simply remove the entry from your SEQS.txt file, leaving no whitespace gap between entries, the parser is handcoded and old and requires entries to be right next to each other.

### WARNING: removing the songslot will also stop that music from being re-randomized into the pool, the entry data is used for both.

example: you want to stop Majora's Mask final fight music from being randomized:  
find the three boss fight song slot entries and remove them from the file:  
mm-mask  
7  
11  
6b  
mm-incarnation  
7  
11  
6a  
mm-wrath  
7  
11  
69  

## Randomizing a song slot without keeping the song itself (removing vanilla MM music from the pool)
If you add "no-recycle" as the last entry in a mm song slot entry, the slot will be randomized but the song itself will be dumped and not added to the pool of songs to be used for music shuffling. This means you can remove MM vanilla music that bugs you while keeping the slot randomized, where removing the entry for the song doesn't remove the music it stop rando from randomizing the slot completely, giving you vanilla music.

example: no more sword school music  
mm-swordschool           
5,3,4                    
18                       
50                       
no-recycle               <- add this line only to the last entry for the song slot

## Music plando: Forcing a specific song into a specific slot for all seeds  
A songslot will only be populated by songs with the same category, with the exception of the luck roll, that puts slightly out of category songs in one slot or another, but only rarely.

If you give your song and songslot their own unique category, like 1229, which isn't even close to the 0-16 categories MMR uses, then only 2 songs can fit into that songslot: the song you want and the vanilla song that gets the same categories as the slot. If you use no-recycle, that vanilla song is removed, leaving you with only the one song you want in that slot.  

example: you always want rainbow road in the aliens slot  
mm-aliens  
51            <- change this to a unique category that hasn't already been set and matches the replacement song  
16  
d  
no-recycle    <- make sure this is set if you only want your replacement music, otherwise there's 50/50 chance of vanilla  

and then change mk64-rr to have the same category:  
mk64-rr  
51            <- change this to a unique category that hasn't already been set and matches the replacement song
24  

example2: you want sm64 wingcap romani version to always play in aliens slot
change the filename from  
sm64-wingcap-romani_24_4.zseq  

to   
sm64-wingcap-romani_24_51.zseq  
--------------------------^  

For the song to only be randomized into the aliens category.  

## Adding more songsequences
There aren't that many sequences not already in rando, but you can add more by looking up their sequence number in the list, finding their instrument set, and adding them as entries in the SEQS.txt file. make sure you name them starting with mm- as the parser is old and dumb and only checks for songslot and no-recycle if the songslot name starts with those.  

example: if you want to randomize piano practice, the music Evan the band leader plays in his room
mm-pianopractice  
16e  
13  
6e  

## I want OOTR sytle music rando without categories, only BGM and Fanfare distinction
Just change every song categories to 0 (BGM) or 8(Fanfare), depending on bgm or fanfare, and MMR should behave like OOTR. You shouldn't need to do it to all the songs only the songslots, as MMR should quickly run out of categories and use any similar categories to fill the slots (0? bgm? anything 0-7 can fit here) it will spam your songlog but up to you if you think changing every song is worth the effort to avoid that. You could also replace every bgm with 0,1,2,3,4,5,6,7 and every fanfare with 8,9,10 bit more tedious but less log spam