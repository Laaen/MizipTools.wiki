## Potential fixes for broken tags

TLDR : Try to use the "Auto-repair" function, if it doesn't work, you can read the following explanations and try to fix your tag manually. If you need help you can open an issue here : https://github.com/Laaen/MizipTools/issues 

### How MiZip tags works  

MiZip tags are based on Mifare Classic, to put it simply it is a storage device whose memory layout looks like this :  

<img width="900" height="500" alt="Mizip_memory_layout" src="https://github.com/user-attachments/assets/97a348c2-7903-4ec7-92f7-04346acdced1" />

It has 5 sectors, each of them has 4 blocks, each block can store 16 bytes .  

The first three blocks of each sector are freely available for data storage (except block 0).  

The last block of each sector contains 2 keys (A and B) these keys are used to read and/or write to the sectors.  

The block 0 is a manufacturer block, its first four bytes are the unique identifier of the tag (UID) followed by its BCC (checksum), the rest are manufacturer data.  

The interesting part (the balance which is stored in the tag) is in the first two blocks of sector 2.  

Some important facts : 
- In our case keys A are used for reading and keys B for writing
- Trying to read or write without the correct keys result in an error
- The keys are supposed to be secret, but thanks to the poor security of MiZip tags, they can be retrieved from the UID value.
- If the trailer block of a sector is corrupted due to for example a bad write, the sector becomes dead, **there is no way to repair a dead sector**
- If the block 0 is corrupted, the whole tag is now dead **there is no way to repair a tag with a corrupted block 0**

### How the application works  

<img width="464" height="684" alt="simple_flow" src="https://github.com/user-attachments/assets/9b671e21-4703-423a-a573-95d3d4008134" />

If the balance is read successfully, the tag's data is displayed, and you can perform the usual actions (change balance, ...)  
  
<img width="494" height="880" alt="Mizip_ok" src="https://github.com/user-attachments/assets/a8557d2e-87b8-44a8-8bcc-6f7448139a64" />

  
Else, you get the message "Not a MiZip tag (Mifare Classic tag)" :  


<img width="502" height="881" alt="Mizip_ko" src="https://github.com/user-attachments/assets/a0606bc8-9909-49e0-98ec-0a2492c297fb" />


### How my tag can become corrupted

There are two dangerous functions in this application :  

- Set new UID
- Write from dump

These two functions rewrite the keys and UID of the tag, any interruption during the process can lead to a corrupted tag with the following consequences :  

- The block 0 is corrupted **in this case there is no way to repair the tag**
- There is a mix of "old" and "new" keys on the tag **in this case the auto-repair feature should be able to repair the tag**
- Sector 2 is incomplete/erased **in this case performing an auto-repair followed by a "write from dump" from an older dump should repair the tag**

