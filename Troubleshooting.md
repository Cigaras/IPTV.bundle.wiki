### Troubleshooting ###

If You encounter errors or some streams do not work please do the following:

1. Try to play the stream in [VLC](http://www.videolan.org/) player, if it fails Your stream is invalid and will not play on any device.

2. Make sure the playlist file is encoded in UTF-8 without BOM using [Notepad++](https://notepad-plus-plus.org/) or similar editor.

3. It might be beneficial to define a specific [protocol](https://en.wikipedia.org/wiki/Streaming_media#Protocols), [audio codec](https://en.wikipedia.org/wiki/Audio_codec), [video codec](https://en.wikipedia.org/wiki/Video_codec), [container](https://en.wikipedia.org/wiki/Digital_container_format#Multimedia_container_formats) or even [user agent](https://en.wikipedia.org/wiki/User_agent) using respective [M3U attributes](Playlist#advanced-attributes) if You have access to this kind of information (issues [#81](https://github.com/Cigaras/IPTV.bundle/issues/81), [#156](https://github.com/Cigaras/IPTV.bundle/issues/156), [#164](https://github.com/Cigaras/IPTV.bundle/issues/164), etc).

4. If urls in Your playlist end with `.ts` changing it to `.m3u8` might help as suggested in issue [#40](https://github.com/Cigaras/IPTV.bundle/issues/40#issuecomment-243913047).

5. Try disabling [Direct Play and Direct Stream](https://support.plex.tv/hc/en-us/articles/200250387-Streaming-Media-Direct-Play-and-Direct-Stream) in Your player settings, this helps 9 of 10 times.

6. If Your player does not have settings mentioned above or they do not work, try switching off option [Optimized for streaming](Preferences) in plug-ins [preferences](Preferences).

7. Check the plug-ins log file *com.plexapp.plugins.iptv.log*, refer to official Plex support page [Plex Media Server Log Files](https://support.plex.tv/hc/en-us/articles/200250417-Plex-Media-Server-Log-Files) for file location. If log is filled with error `No playable sources found` then player is unable to play the stream and there is nothing I can do until Plex updates it, otherwise submit a [ticket on GitHub](https://github.com/Cigaras/IPTV.bundle/issues/new) or post on [Plex forum](http://forums.plex.tv/discussion/83083/rel-iptv-bundle-plugin-that-plays-iptv-streams-from-a-m3u-playlist/p1) with log and playlist files attached and I or other users will try to help You. Please keep in mind that plug-in [does not play videos by itself](Compatibility-and-limitations) so if there are no errors in log file and streams simply do not play most of the times we wont be able to help, Plex player would be the one to blame.