1. **[Playlist](https://github.com/Cigaras/IPTV.bundle/wiki/Playlist) filename or URL** - Multiple entries can be entered separated with semicolon. Please keep in mind that default file playlist.m3u will be overwritten on update. More info can be found at [Playlist wiki page](Playlist).

2. **[XMLTV](https://github.com/Cigaras/IPTV.bundle/wiki/Program-guide) filename or URL** - Multiple entries can be entered separated with semicolon. More info can be found at [Program guide wiki page](Program-guide).

3. **Local path or URL where images are stored** - If left empty images will be loaded from Resources folder ([#96](https://github.com/Cigaras/IPTV.bundle/issues/96)).

4. **Use filename as a group name if [group-title attribute](https://github.com/Cigaras/IPTV.bundle/wiki/Playlist#attributes) is not available**

5. **Try to use group or stream title with a .png extension for a filename if [logo attributes](https://github.com/Cigaras/IPTV.bundle/wiki/Playlist#attributes) are not provided** - At the moment "+" symbol is replaced by space for some reason, so if You have an item named something like "TV+" then logo file should be named "TV .png" ([#108](https://github.com/Cigaras/IPTV.bundle/issues/108), [#126](https://github.com/Cigaras/IPTV.bundle/issues/126)). **If this option is disabled, plug-in will try to use program guide icons** ([/tv/channel/icon](http://wiki.xmltv.org/index.php/XMLTVFormat)) if [logo attributes](https://github.com/Cigaras/IPTV.bundle/wiki/Playlist#attributes) are not provided ([#130](https://github.com/Cigaras/IPTV.bundle/issues/130)).

6. **Sort [groups](https://github.com/Cigaras/IPTV.bundle/wiki/Playlist#attributes) by name**

7. **Sort streams by name**

8. **Number of items to show per page** - High number might break the plug-in.

9. **Number of hours to look forward when displaying program guide** - High number might break the plug-in.

10. **Enable search** - Will add a new button to main menu to search for playlists items by title, will not work on some devices ([#106](https://github.com/Cigaras/IPTV.bundle/issues/106)).

11. **Enable manual playlist reload** - Will add a new button to main menu ([#99](https://github.com/Cigaras/IPTV.bundle/issues/99), [#116](https://github.com/Cigaras/IPTV.bundle/issues/116)).

12. **Enable manual program guide reload** - Will add a new button to main menu.

13. **Enable preferences on other devices than Plex Web** - Will add a new button to main menu, will not work on most devices.

14. **At what hour should plug-in automatically reload the [M3U](https://github.com/Cigaras/IPTV.bundle/wiki/Playlist) files?** - Automatically reloads playlist once a day. If set to "on start" playlist will be reloaded every time starting the plug-in, however please keep in mind that Plex likes to keep plug-ins in the background so it might require to restart the Plex Media Server for playlist to reload. If playlist filename is changed in preferences it will reload automatically in the background independently of this setting. You can always force playlist reload manually by enabling manual reload above and clicking new button in the main menu ([#99](https://github.com/Cigaras/IPTV.bundle/issues/99), [#116](https://github.com/Cigaras/IPTV.bundle/issues/116)).

15. **At what hour should plug-in automatically reload the [XMLTV](https://github.com/Cigaras/IPTV.bundle/wiki/Program-guide) files?** - Automatically reloads program guide once a day, best use would be to set one hour after [WebGrab+Plus](http://webgrabplus.com/) grabs program guide for a new day. You can force program guide reload manually by enabling manual reload above and clicking new button in the main menu.

16. **Custom [User-Agent](https://en.wikipedia.org/wiki/User_agent) string** ([#79](https://github.com/Cigaras/IPTV.bundle/issues/79), [#156](https://github.com/Cigaras/IPTV.bundle/issues/156), [#164](https://github.com/Cigaras/IPTV.bundle/issues/164)).

17. **Optimized for streaming** - Switching this off might force PMS to transcode everything even when [Direct Play and Direct Stream](https://github.com/Cigaras/IPTV.bundle/wiki/Compatibility-and-limitations) options are unavailable. Can be overridden for individual playlist items with [advanced attributes](https://github.com/Cigaras/IPTV.bundle/wiki/Playlist#advanced-attributes).