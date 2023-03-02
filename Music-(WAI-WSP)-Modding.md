First make sure you hav Wwise 2014 installed and F-SERVO configured [as described here](./Getting-Started#wwise-cli-path).

Music & voice line modding changes several files. But you don't have to worry about it, since F-SERVO does it for you. All files are in [Nier Automata]\data\sound  
- stream\\*.wsp: Container for .wem files
- WwiseStreamInfo.wai: Information on where to find which .wem file
- bgm\\BGM.bnk: For music mods only. Controls music playback & looping
- audioModsMetadata.json: Created by F-SERVO. Information about what audio mods are installed.

- End users need [Music Mod Manager](https://www.nexusmods.com/nierautomata/mods/369) to install mods.

# Short overview of modding steps

1. Open WwiseStreamInfo.wai  
   (optionally) "Revert all changes"
2. Open .wem from .wsp
3. "Select WAV"
4. "Replace WEM"
5. Save
6. (for music only) Edit BNK playlists
7. After you're done, "Package Mod"

# Detailed instructions

## Starting

- Open WwiseStreamInfo.wai from [NierAutomata]\data\sound
- If this is the first time opening the file, you'll have to select where you want to extract the audio files.
- If you're starting a new mod and have previously made any changes, right click on the .wai and press "Revert all changes".

## Replacing .wem files

- First you have to find the files you want to edit.  
  If you're searching for a specific song, [here's a list of all the songs and their files](https://github.com/ArthurHeitmann/NierDocs/blob/master/docs/audio/Music_WEMs.md).  
  [Here's](https://github.com/ArthurHeitmann/NierDocs/blob/master/docs/audio/voiceLinesEn.md) a (not 100% complete) list of voice lines.
- Open the .wem :)
- If you want, you can "Export as WAV", if you want to edit the original file.
- Select a new WAV file with "Select WAV".
- (optionally) enable or disable "Volume normalization". Enabling it usually makes it a bit quieter.
- "Replace WEM" and wait for it to finish. (This uses Wwise in the background)
- Save
- If you're editing music, the wem will probably be used in several BNK playlists (list on the right). In order for it to play properly you have edit most of them. More in the next section.

## Editing BNK playlists


