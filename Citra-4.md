## How to Dump Titles Installed to a 3DS System

#### Note on DLC and updates
The latest version of Citra now supports DLCs and updates. Please see [[Dumping Updates and DLCs]] on how to dump them.

---

### threeSD
[threeSD](https://github.com/zhaowenlan1779/threeSD) is a tool written to help import data from your 3DS for Citra more conveniently.

Refer to threeSD [Quickstart Guide](https://github.com/zhaowenlan1779/threeSD/wiki/Quickstart-Guide) for importing your installed titles, updates, DLCs, save data, extra data, system files, etc. Note that you'll still need a hacked 3DS with GodMode9 to obtain your keys so that threeSD can decrypt the data on your SD card.

### GodMode9
With the onset of sighax and boot9strap, the supported method of dumping games and system applications is GodMode9.

#### Required tools
- [Latest version of GodMode9](https://github.com/d0k3/GodMode9/releases/latest)
- 3DS system with [boot9strap](https://3ds.guide/)
- SD card with enough space to hold the dump; 8GB or higher recommended
- SD card reader (preferred), or a way to use wireless file transfer

#### Instructions
1. Set up GodMode9 using the quick start guide [here](https://github.com/d0k3/GodMode9#quick-start-guide). Boot9Strap is recommended.
2. Put the SD card into the 3DS.
3. Boot into GodMode9.

![The GodMode9 root screen](http://i.imgur.com/nTi5Bag.png)

4. Using the D-Pad, navigate to the drive applicable to the type of title you wish to dump.
 - **User Installed Title**: Navigate to `[A:] SYSNAND SD`
 - **System Title**: Navigate to `[1:] SYSNAND CTRNAND`
5. Press (A) to enter the drive.
6. Use the D-Pad to navigate to `title` directory.
7. Hold down (R) and press (A) to open the folder search menu.
8. Press (A) to search for titles in the current folder.
9. Press (A) to continue.

![The GodMode9 title listing](http://i.imgur.com/010TvpR.png)

10. Use the D-Pad to navigate to the title you want to dump.
11. Press (A) to select the TMD file.
12. Press (A) to open the TMD file options.
13. Use the D-Pad to navigate to the `Dump CXI/NDS file` option.
14. Press (A) to start dumping the title.
15. Press (A) to continue.
16. Hold down the Right shoulder button and press (START) to power off your 3DS.
17. Put the SD card in your computer.
18. Navigate to the `./gm9/out` folder on your SD card.
19. Identify the title. The format of the file name [may be one of the following](https://github.com/d0k3/GodMode9/blob/ebf904a2c2f0d992a58698d09dd78f593db441c9/source/game/gameutil.c#L1853):
 - `<Title ID> <Title Name> (<Product Code>) (<Region>).cxi`
 - `<Title ID> (<Product Code>).cxi`
20. Copy the CXI to a folder on your computer.

You can now use this ROM with Citra. You can open them directly from the menu bar (`File > Load File`), or, to view all of your library from Citra, double click the + icon in the middle of Citra. You can also add it to a separate directory by double clicking on `Add New Game Directory`.

##### There was an error with dumping
* Make sure you are using the [latest version of GodMode9](https://github.com/d0k3/GodMode9/releases/latest).
* Try redownloadling the title from the eShop.