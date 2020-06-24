You can identify what instruments exist in which bank by using DeathBasket's audiobank reference found here: https://sites.google.com/site/deathbasketslair/zelda/majoras-mask/instrument-lists   

### Mislabeled instruments

There are some issues with this list, some instruments are not labeled correctly:

0x20 Bass is not the same as 0x13 or 0x24 bass, I don't know if its a different sample or a different envelope, but its different.

17:06 is sometimes called "Fantasia" in some sound fonts, but the other bell pad in that instrument sounds completely different, 

### Extra instrument sets

This old list is missing a few banks that contain instrument we can use in custom instrument sets:

bank 02 exploration  
*  01-0e are birds  
*  0f is some kind of whitenoise, water fall?  
*  11 is east wind  
*  12 is rain  
*  13 is thunder  
*  14 is another thunder sample  
  
bank 26 exploration  
* 00 Bent Drum
* 01 Slap and drum
* 02 Cuica
* 03 Kalimba
* 04 Kalimba

bank 27 exploration (GuruGuru's theme)
*  00 
*  01 is ethnic drums
*  02 is Bassoon / Oboe of love
*  03  
*  04 Sleighbells
*  05 Bent drum
*  06 is Accordion
*  07 is Sitar

bank 28 is a real bank, but it has instruments that have bad pointers to broken bird samples. It is not used by any vanilla music in the game, it is probably left over from development, and since its unused, we can use it ourselves for ANYTHING, but don't bother taking the instruments from here they are garbage.

### Percussion kits
DB's list does not include the percussion kits each instrument set has, which I've explored myself found here:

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

The wave instruments seem to be static across all instrument sets:
