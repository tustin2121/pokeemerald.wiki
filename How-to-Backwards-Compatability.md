If you're planning on making a hack and updating it with bugfixes and additional content in the future, you're going to have to deal with players wanting to migrate their save files forward to the new version of your hack. Which usually means dancing around making any major changes to the save file structures, and/or fretting when that does happen. This tutorial will provide advice on how to do save file versioning and forward migration, so you don't have to worry as much about making major changes to the save file.

# Part 1: Save Versioning

Adding a version to the save data is simple and easy. If you've already released your hack and people's save files are out there, don't worry, it's not too late. This method is designed to handle the case where the old version of your game's save is unversion.

## Step 1: Saving off the old struct

(If you haven't released your game yet and don't care about maintaining backwards compatibility with vanilla, you can skip this step.)

First, in order to maintain backwards compatibility, we will need to save off the structure of the previous save file. Create a new file `include/save.v0.h` and add header guards like the other include files have. Now head into your `include/global.h` file and copy save file structures over!

What structures you copy over depends on what kind of edits you plan to make to the save structure. At minimum, you'll want to be copying the entiery of `struct SaveBlock2` and `struct SaveBlock1`. However, if you're planning on changing any of the substructures, you'll want to copy those over as well.

Importantly: every structure you copy, you should rename the structure by suffixing `_v0`. As in, `struct SaveBlock2_v0` and `struct SaveBlock1_v0`. This indicates that these structures are for "version 0" of the save data. (Version 0 is the version before we implement save data versioning.)

From now on, the version that lives in `global.h` is the "current" version. (If you want to move the structs out of `global.h` and into, like `save.v-current.h` or something and just include that file in `global.h`, you can do that too. It will make future versioning easier to just save off a copy of this file. Do not include `save.v0.h` in global.h; it doesn't need to be globally seen.)

## Step 2: Adding the version number

Now that the old version of the save structure is stored safely elsewhere in the codebase, we can add the version number to the save file! Make the following changes in `global.h`:

```diff
 struct SaveBlock2
 {
+    u8 _saveSentinel; // 0xFF
+    // u8 unused;
+    u16 saveVersion;
     u8 playerName[PLAYER_NAME_LENGTH + 1];
     u8 playerGender; // MALE, FEMALE
     u8 specialSaveWarpFlags;
```

Yes, we are adding the save version to the front of the save block. This will shift all the data down in the save block, so any offset comments you may have before the fields will be outdata, and you may just want to remove them. 

Here's why we're doing this:
- In order to determine if a save needs to be updated, we need a version number. But the previous version of the save doesn't have a version number yet, so we go for the next best thing: would the save be invalid in the previous format?
- The value 0xFF is the "end of string" terminator character, and if we find that at the beginning of a string, that means the string is empty. A valid save file cannot have a player name that is an empty string.
- So in the future, when loading the save file, we check the first byte of the save structure, where normally the first letter of the player name would be. If it is NOT a 0xFF, then it is a version 0 save. If it IS a 0xFF, then we know there's a save version we can read.
- (Side note, due to struct padding rules, there's an unused byte, marked above. Feel free to put a game id or something in there, but that's outside the scope of this tutorial.)

Now that we have a field for save versions, time to fill that in! In `new_game.c`:

```diff
 void NewGameInitData(void)
 {
     if (gSaveFileStatus == SAVE_STATUS_EMPTY || gSaveFileStatus == SAVE_STATUS_CORRUPT)
         RtcReset();
 
     gDifferentSaveFile = TRUE;
+    gSaveBlock2Ptr->_saveSentinel = 0xFF;
+    gSaveBlock2Ptr->saveVersion = 0xFF;
     gSaveBlock2Ptr->encryptionKey = 0;
     ZeroPlayerPartyMons();
     ZeroEnemyPartyMons();
```



# Part 2: Warning the Player

# Part 3: Migrating the Saves