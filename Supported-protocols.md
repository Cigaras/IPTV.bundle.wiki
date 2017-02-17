### Supported protocols ###

* **[HTTP]** should work on most devices natively, no specific configuration required.

* **[RTSP]** should work on most devices natively, no specific configuration required.

* **[RTMP]** requires special Framework Flag that makes plug-in incompatible with some older devices/players (like my TV) and is disabled by default. You can enable it in Preferences, but You need to manually uncomment 14th line in *Info.plist* file for RTMP streams to work: find ```<!--<string>UseRealRTMP</string>-->``` and change it to ```<string>UseRealRTMP</string>```.

    As Plex no longer supports webkit players, You can no longer use full RTMP urls like this:

    ```
    rtmp://shopnbc.fmsls.entriq.net:443/live/ playpath=live_01@13361 swfurl=http://shopnbc.img.entriq.net/img/ShopNBCLivePlayer/main.swf pageurl=http://www.shopnbc.com/
    ```

    You can only use single URL address without attributes, for example:

    ```
    rtmp://shopnbc.fmsls.entriq.net:443/live/live_01@13361
    ```

    If Real RTMP option in preferences is disabled, plug-in will try to play stream over HTTP protocol, some streams work that way. If Real RTMP option is enabled, but ```UseRealRTMP``` flag in *Info.plist* file is disabled, then Plex will try to use [its own hosted SWF player](http://www.plexapp.com/player/player.php) and will fail because as mentioned above Plex no longer supports webkit players.

* **[MMS]** did not work for me on any tested devises, but plug-in will try to play MMS videos over HTTP protocol.

* **[UDP]** and **[RTP]** do not work, [udpxy](http://www.udpxy.com/index-en.html) or similar service is required to convert it to HTTP as suggested in issue [#32](https://github.com/Cigaras/IPTV.bundle/issues/32).

Keep in mind that all streams are unique and Plex will not be able to play all of them, not because of plug-ins fault but because of Plex players limitations (read [Compatibility and limitations][5]).