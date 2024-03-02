# Wiki - Flipper Fiend and VPX Standalone resources

This will be a resource for the FlipperFiend app when it's released. It will also be a repository of general knowledge for alt-platform VPX users.

## Here are ten things I’ve learned about VPX on my Mac so far:

1. Standalone builds (basically nightlies) are available from the official [vpinball GitHub actions page](https://github.com/vpinball/vpinball/actions). Standalone branch builds are plentiful, some may be more broken than others.

2. There are standalone fixes for many tables available from https://github.com/jsm174/vpx-standalone-scripts . You'll learn more doing the fixes yourself by hand, but this is easier. 

3. Fixing scripts by hand: https://github.com/vpinball/vpinball/blob/standalone/standalone/README.md#workarounds . If you can do bash, .bat, python, powershell or any other programming language, VBS isn't too hard. Roughly 1 in 3 tables I’ve tried need a VBS sidecar to show DMD or fix multidimensional array compatibility issues.

4. M1/M2M3 Macs are pretty capable with VPX in desktop mode. I get 60-120FPS on my M1 with 32GB shared RAM/VRAM and the built in screen (3.5k?). My beefy PC stutters with more tables than my Mac does, and usually needs more tinkering.

5. Some of the default keys for VPX (like right magna save) aren't included on the MacBook keyboard. You still have left magna-save to navigate menus, and 99% of games don't require a magna-save key. You can also map a key.

6. Vpxtool is worth knowing about: https://github.com/francisdb/vpxtool . It can act as a text-based frontend, extract VPX files, and a few other utilities.

7. 10.8.1 runs well for most tables on my Mac. I switch to 10.8.0 if a table has problems on 10.8.1.

8. DirectB2S support is undocumented at best for standalone. There's a way to build a .dll equivalent that I haven't grokked yet.

9. DMD support is pretty solid, but you might have to edit the VBS.

10. Streaming the playfield to a vertical iPad over airplay works with some extra lag. Streaming backglass/dmd to iPad over airplay would be awesome.


## Multiscreen and directB2s support
Macs can drive multiple displays without too much hardship. Airplay isn't great for playfields due to latency, but it's just fine for a DMD. The challenge I've encountered is directB2s support. Batocera Linux has solved for it, and the repo I'm looking at right now is [VPXDS](https://github.com/jsm174/vpxds). If it'll build on a Mac, it might be all we need. I'll update when I do some testing (or someone jump in and see if it builds).