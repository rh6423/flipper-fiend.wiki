# Wiki - Flipper Fiend and VPX Standalone resources

This will be a resource for the FlipperFiend app when it's released. It will also be a repository of general knowledge for alt-platform VPX users.

## How do I install Visual Pinball/VPinball/VPX?

Detailed instructions and a list of tables that work on my Mac can be found [here](https://github.com/rh6423/flipper-fiend/wiki/Getting-started-with-Visual-Pinball-(VPX)-on-a-Mac).

## VPX won't open on my Mac because the app is unsigned or the developer is not trusted

This is covered in [link above](https://github.com/rh6423/flipper-fiend/wiki/Getting-started-with-Visual-Pinball-(VPX)-on-a-Mac). You may need to [disable gatekeeper](https://github.com/rh6423/flipper-fiend/wiki/Running-unsigned-apps-(like-VPX)-on-macOS), run VPX, and re-enable. This is required on macOS 13 and 14 for sure, possibly other versions?

## "The table I want to play won't run, what do I do?"

(Assuming you're running VPX standalone on a non-Windows platform)

1. There are standalone fixes for many tables available from [here](https://github.com/jsm174/vpx-standalone-scripts). If they have a patched script for the table you want to play, just download it (the .vbs file) and put it next to the VPX file for the table with the same name. This usually works. 

2. Fix the table script by hand. The [vpinball standalone GitHub page](https://github.com/vpinball/vpinball/blob/standalone/standalone/README.md#workarounds) has solutions for common issues. DMD and DTArray fixes seem to be the most common ones needed. If you can do bash, .bat, python, powershell or any other programming language, VBS isn't all that hard.

3. Since you're already messing with the code, [there's a folder of text files in the VPX source code](https://github.com/vpinball/vpinball/tree/master/txt) that you should check out. CommandReference.txt will explain all those parameters in the VBS scripts that aren't defined locally. These are all the "built-in" VPX variables that can be used in a script.

## I want to make or mod tables on a non-windows platform

* To do it all today, you need Windows. I haven't found a way to assemble a .vpx file on a Mac.
* You can use vpxtool to extract the contents of a .vpx file, and you can tinker with the images, but you'll need a windows platform to reassemble it. Might be a way to do that using GitHub actions, but I'll leave that as an exercise for the reader.
* Script mods are straightforward, and can be left as .vbs sidecar files next to the .vpx. This opens up things like sound mods.
* Finally, if you're going to mod a table, check the download page for permission to mod. Many authors explicitly grant permission to mod without approval, many others want you to ask first.

## Here are some other things I’ve learned about VPX on my Mac so far:

1. Standalone builds (basically nightlies) are available from the official [vpinball GitHub actions page](https://github.com/vpinball/vpinball/actions). Standalone branch builds are plentiful, some may be more broken than others.

2. M1/M2M3 Macs are pretty capable with VPX in desktop mode. I get 60-120FPS on my M1 with 32GB shared RAM/VRAM and the built in screen (3.5k?). My beefy PC stutters with more tables than my Mac does, and usually needs more tinkering. Limited to 60FPS with external monitors (even the nice Apple ones).

3. Some of the default keys for VPX (like right magna save) aren't included on the MacBook keyboard. You still have left magna-save to navigate menus, and 99% of games don't require a magna-save key. You can also map a key.

4. Vpxtool is worth knowing about: https://github.com/francisdb/vpxtool . It can act as a text-based frontend, extract VPX files, and a few other utilities.

5. 10.8.1 runs well for most tables on my Mac. I switch to 10.8.0 if a table has problems on 10.8.1.

6. DirectB2S support is undocumented at best for standalone. There's a way to build a .dll equivalent that I haven't grokked yet.

7. DMD support is pretty solid, but you might have to edit the VBS.

8. Streaming the playfield to a vertical iPad over airplay works with some extra lag. Streaming backglass/dmd to iPad over airplay would be awesome.


## Multiscreen and directB2s support
Macs can drive multiple displays without too much hardship. Airplay isn't great for playfields due to latency, but it's just fine for a DMD. The challenge I've encountered is directB2s support. Batocera Linux has solved for it, and the repo I'm looking at right now is [VPXDS](https://github.com/jsm174/vpxds). If it'll build on a Mac, it might be all we need. I'll update when I do some testing (or someone jump in and see if it builds).