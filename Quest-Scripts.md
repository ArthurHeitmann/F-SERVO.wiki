

# 1. When are which files active?

All script files are inside .dat files. There's only a small number of .dat files active at a time. There are 4 categories that control what files are active:

- `corehap.dat`  
  Always active  
  Folder: `core`
- game phases
  - `p100`: Route A/B, before the big bang
  - `p200`: Route A/B, after the big bang
  - `p300`: Route C  
  Folders: `ph1`, `ph2`, `ph3`
- map areas  
  Examples: City Ruins (`r100`+`r200`), Resistance Camp (`r110`), Factory (`r120`), Amusement Park (`r130`), ..., The Tower (`r500`), Copied City (`r501`), ...
  Folders: `st1` (main map areas), `st2` (City Ruins, after big bang), `st5` (underground)
- Side quests  
  Example: `q110` (side quest Lost Girl)  
  Hacking mini games are also in the same category
  Folder: `quest`

All of the files are in data002/012.cpk and data100.cpk for DLCs. You find the (almost) full list of files [here](https://github.com/ArthurHeitmann/NierDocs/blob/master/docs/cpkAndDttContents/cpkAndDttContents.md).

So, for example if you want to add some NPC or enemies to the factory, you have to edit `st1/r120.dat`.

- dat
- pak
- xml
- groups & conditions/tokens
- file locations

2. How are files executed?
- actions
- enabled, disabled, blocking
- execution order
- commands
	- enable, disable reset
- conditions
- areas
- entities

3. Editing files
- condition types
- blender sync
- cutscene
- scene state
- hash

4. ruby scripts
- ScriptActions
- variables
- triggers
- trigger state
- enable, disable, reset
- dialogue + selection

