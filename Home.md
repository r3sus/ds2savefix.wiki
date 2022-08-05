Welcome to the ds2savefix wiki!

The Save Fixer: 
- single for both games (ds1/2)
- supports PC and X360
- removes the NG+ intro  

Get it [here](https://github.com/r3sus/ds2savefix/releases/tag/0.2).  

Backup your saves before use!

## X360

[To import save files from x360](https://digiex.net/threads/how-to-configure-a-usb-memory-stick-to-be-used-as-xbox-360-storage-saves-profiles.9240/).  
There are plenty more info on web.  

## PS3  
[To import save files from PS3 (Steps 1-3)](https://steamcommunity.com/sharedfiles/filedetails/?id=882815494).  
_ for ds1, edit the HED-DATA directly as it's unprotected.  
_ ds2:  
- decrypt the saves first with [PS3-Save-Decrypter](https://github.com/r3sus/PS3-Save-Decrypter)
- manually edit HED-DATA
- fix checksums with [deadspace-checksum-fixer](https://github.com/bucanero/ps3-save-decrypters/releases) or [DS2_Checksum_Fixer](https://github.com/bucanero/ps3-save-decrypters/blob/master/deadspace-checksum-fixer/samples/DS2_Checksum_Fixer.exe)
- encrypt back  
For RPCS3 omit crypt stages.  