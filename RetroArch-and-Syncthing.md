# RetroArch & Syncthing

slot. uses the same cores and save files as RetroArch. With RetroArch's folders, both apps share the same saves. With Syncthing, they also reach other devices.

## Share saves with RetroArch

1. In RetroArch, turn on **Settings → Directory → Sort Saves into Folders by Core Name** and **Sort Save States into Folders by Core Name**.
2. In slot., **START → Library → Saves & States**: choose RetroArch's `saves` folder, then its `states` folder.

In-game saves now work in both apps. Save states too, when both use the same core. After a game was played in RetroArch, slot. resumes from RetroArch's state.

Good to know:

- Not every save ends in `.srm` (Lynx, Pokémon mini, Neo Geo Pocket, Neo Geo, PICO-8): see [Storage Reference](Storage-Reference#save-files).
- **Neo Geo memory cards:** in RetroArch, set FinalBurn Neo's **Memory card mode** to **Per-game**.
- **bsnes:** its states work in both apps since 3.2; states made by older versions of slot. no longer load (in-game saves are kept).

## Syncthing

[Syncthing](https://syncthing.net/) keeps folders in sync between devices, without a cloud. It can share the save folders, or the whole [slot. folder](slot.-Folder) with labels, collections, settings and every state (RomM only syncs the resume state). The status bar can show whether Syncthing or BasicSync is running (**Settings → Interface → Status Bar → Apps**).

---
**Previous:** [RomM](RomM) · **Next:** [Home App & Apps](Home-App-and-Apps)
