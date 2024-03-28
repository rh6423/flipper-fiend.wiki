## Getting VPX

There are "soft launched" release builds available from the [VPinball GitHub Actions page](https://github.com/vpinball/vpinball/actions/runs/8403824807). 
1. Download the one that matches your architecture (macOS-arm64 is M1/2/3, Intel is Intel). I haven't tested with any Intel machines, so I can't tell you how it runs there.
2. Double-click the zip file to extract
3. Double-click the dmg file open the image
4. Drag VPinballX_GL.app to (optionally) your Applications folder or to another location. The app file can be in a Pinball folder in your home directory where you also keep all your .vpx table files, or anywhere else you like.
5. Once you move VPinballX_GL.app to its new home, double click on it. You may get warnings about running apps from untrusted developers. [This page](https://github.com/rh6423/flipper-fiend/wiki/Running-unsigned-apps-(like-VPX)-on-macOS) has help, and there's also a [doc from Apple](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/14.0/mac/14.0).
6. Once you execute VPinballX_GL.app successfully, you should get the popup below. This tells you that VPinballX_GL.app is now registered as the app to open .vpx files, and that the necessary directories have been created in your home directory. VPX is now installed, so click OK.

![Warning dialog](https://github.com/rh6423/flipper-fiend/blob/main/images/warning.png)

## VPX directories
On macOS a user's home directory is typically /Users/username. In terminal, you can also use the shortcut ~/ for /Users/username. Installing and running VPX for the first time creates a couple of directories in your home directory. [PinMAME](https://github.com/vpinball/pinmame) is a helper app bundled with VPX that simulates the electronic hardware found in many pinball machines. You'll probably use the roms folder frequently, so you might want to create a shortcut.

### PinMAME directory
* $ ls -l ~/.pinmame/
* total 0
* drwxr-xr-x    9 rxhunter  staff    288 Mar 22 08:25 altcolor
* drwxr-xr-x    7 rxhunter  staff    224 Feb 24 20:15 altsound
* drwxr-xr-x  261 rxhunter  staff   8352 Mar 27 23:09 cfg
* drwxr-xr-x  264 rxhunter  staff   8448 Mar 27 23:09 ini
* drwxr-xr-x   11 rxhunter  staff    352 Mar 15 10:06 memcard
* drwxr-xr-x   17 rxhunter  staff    544 Feb 21 07:52 music
* drwxr-xr-x  264 rxhunter  staff   8448 Mar 27 23:09 nvram
* drwxr-xr-x  319 rxhunter  staff  10208 Mar 27 23:09 roms
* drwxr-xr-x    5 rxhunter  staff    160 Feb 17 15:18 samples


### VPinball directory

* $ ls -l ~/.vpinball/
* total 7328
* drwxr-xr-x  489 rxhunter  staff    15648 Mar 27 23:09 Cache
* -rw-r--r--@   1 rxhunter  staff     7477 Mar 28 10:34 VPReg.ini
* -rw-r--r--@   1 rxhunter  staff    18249 Jan 30 00:58 VPinballX.bak
* -rw-r--r--@   1 rxhunter  staff    29446 Mar 28 11:24 VPinballX.ini
* -rw-r--r--@   1 rxhunter  staff      426 Mar 28 10:39 altsound.log
* -rw-r--r--@   1 rxhunter  staff      613 Mar 24 17:45 gamecontrollerdb.txt
* drwxr-xr-x  157 rxhunter  staff     5024 Mar 27 20:27 user
* -rw-r--r--    1 rxhunter  staff  3269732 Mar 28 11:24 vpinball.log

**IMPORTANT**
* _Solid state (SS)_ pinball machines usually require a ROM file. This ROM simulates the electronics inside the machine. 
> * ROMs go in ~/.pinmame/roms folder. If Finder doesn't show you files and folders like .pinmame that start with a dot, you can open a terminal and run "open ~/.pinmame/roms" to open a finder for this folder.
> * [vpforums.org](https://www.vpforums.org) has ROMs for some games. There are also other archives of ROMs on the Internet. Consult local intellectual property law for your jurisdiction, and please obey all local laws and speed limits.
* _Electro-Mechanical (EM)_ tables (mostly those made before 1977) don't require a ROM.



## VPX Tables that work unmodified on a Mac with VPX 10.8

* All of these tables function unmodified on my MacBook Pro M1 with 32GB shared RAM/VRAM. You won't need to download or edit a .vbs, just get the table download (use [VPS](https://virtual-pinball-spreadsheet.web.app) to find the and download them.
* Many other tables only require a downloaded .vbs file to function. You'll find a list of tables and script downloads [here](https://github.com/jsm174/vpx-standalone-scripts). Most of these will work.
* VPX version tested: Visual Pinball v10.8.0 Beta (Rev. 1941 (768ee0d), macos OpenGL 64bits)
* If you have 8GB and hit performance issues, try some of JP's tables from the list. They're less resource intensive, play really well, and still look great.

## The tables

* 301 Bullseye (Grand Products 1986)
* 4 Aces (Williams 1970) JP_VPX8
* 4X4 Atari
* Aaron Spinlling (Data East 1992) v1.02
* Amigo (Bally 1974)_Teisen_MOD
* Apache (Playmatic 1975)1.1.0
* Apache! (Taito 1978)
* Apollo 13 (Sega 1995) w VR Room v2.1.3
* Attack from Mars LE v5_VPX8
* Avengers,TV Series FINAL
* Bad Cats (Williams 1989) VPW 3.0
* Batman (Data East 1991) VPW v1.1
* Baywatch (Sega) 1.0.5
* Beavis and Butt-head_Pinballed
* Big Bang Bar (Capcom 1996) VPW v1.0
* Black Pyramid (Bally 1984) v4
* Black Rose (Bally 1992) VPW v1.4
* Bond 60th Anniversary Pup Part 1
* Bond Final  timblo V1.10
* Catacomb (Stern 1981)
* Champion Pub (Williams 1998) v1.43
* Cleopatra (Gottlieb 1977) 1.0b
* Cosmic Princess (Stern - 1979) v4
* Count-Down (Gottlieb 1978) v4
* Death Wish 3 (TBA 2019)
* Dr. Dude (Bally 1990)v3.0
* Eight Ball Deluxe (Bally 1981)_Bigus(MOD)2.0
* Elvira and the Party Monsters (Bally 1989) v1.03
* Embryon (Bally 1981) w VR Room v2.0.2
* Fish Tales (Williams 1992) VPW v1.0
* Genesis(Gottlieb1986)SG1bsoNModV1.2
* Genie (Gottlieb 1979)_Bigus(MOD)2.0
* Gold Ball (Bally 1983) 1.0
* Hot Tip (Williams 1977) - v1.0
* JP's Addams Family (Bally 1992) JP_VPX8
* JP's Avengers Classic LE (Stern - 2012) v5_VPX8
* JP's Cyclone (Williams 1988) v4
* JP's Friday the 13th v4
* JP's IT - Pinball Madness v4
* JP's IronMan 2 v4
* JP's Mephisto (Cirsa 1987) v4
* JP's Seawitch (Stern 1980) v4
* JP's Space Cadet v4
* JP's Spiderman v5 VPX8
* JP's Star Trek LE (Stern 2013) v4
* JP's Terminator 2 v4
* JP's Terminator 3 (Stern 2003) v4
* JP's WOW-Monopoly v4
* JP's Whoa Nellie! v41
* JP's Wrath of Olympus v4
* JP_s Deadpool V5
* Joker Poker (Gottlieb 1978) 1.1
* Joust (Williams 1983) MOD v1.0
* Mystic (Bally 1980)
* Pabst Can Crusher(Stern 2016)1.0
* Panthera (Gottlieb 1980) v4
* Paragon (Bally 1979)
* Popeye Saves the Earth (Bally 1994) v1.25
* Riverboat Gambler (Williams 1990) 1.0
* Rollercoaster Tycoon (Stern 2002) v4.3
* Sands of the Aton
* SilverBall Mania (Bally 1978) v1.2
* Space Invaders (Bally 1980) v4
* Space Mission (Williams 1976) 1.1
* Space Patrol (Taito 1978)
* Space Train (MAC 1987) 1.2a
* Spy Hunter (Bally 1984)_Bigus(MOD)1.0
* Star_Trek_The_Next_Generation_Williams_1993_VPW_Mod_v1.1
* Super_Mario_Brothers
* Supersonic (Bally 1979) v4
* TOTAN4k 1.5
* The Incredible Hulk (1979) 1,3
* The Machine - Bride Of Pinbot (Williams 1991)2.1
* The Machine-Bride Of Pinbot (Williams 1991)_VPW_1.0.4
* The Shadow (Bally 1994)_Bigus(MOD)1.0
* The Wiggler (Bally 1967)
* They Live 2023 balutito mod
* TimeLord3.0.5c
* Who Dunnit 1947 (Bally 2021)
* Wizard! VPX v1.03 - pinball58
* World Series (Gottlieb 1972)_Teisen_MOD

