### Compatibility and limitations ###

By default Plex Media Server [does](http://forums.plex.tv/discussion/84637/problems-getting-live-http-stream-into-channel) [not](https://forums.plex.tv/discussion/comment/475261#Comment_475261) transcode live streams and leaves this job to players, however in some players it is possible to **switch [Direct Play and Direct Stream](https://support.plex.tv/hc/en-us/articles/200250387-Streaming-Media-Direct-Play-and-Direct-Stream) off** and then server will do the heavy lifting.

If You are the unlucky user without mentioned options then in plug-ins preferences there is an option Optimized for streaming - switching this off [might force PMS to transcode everything](https://forums.plex.tv/discussion/comment/828497/#Comment_828497) even when Direct Play and Direct Stream options are unavailable, however there is no [documentation](https://forums.plex.tv/discussion/172923/plugin-development-documentation) available for this MediaObject property and I can not confirm that it works the way I imagine it.

You can also try running a dedicated transcoding service and get Your streams in [preferable format](https://forums.plex.tv/discussion/comment/539331#Comment_539331), [VODServer](http://vodserver.sourceforge.net/) might be a good and free example for Windows.

One more flaw of this plug-in is that it has no control over audio tracks if stream has multiple. Some players can change the track, some can not, but plug-in can not pre-define one and I have [no solution](https://forums.plex.tv/discussion/85178) at the moment.

### Supported protocols ###

* **[HTTP](http://en.wikipedia.org/wiki/HTTP_Live_Streaming)** should work on most devices natively, no specific configuration required.

* **[RTSP](http://en.wikipedia.org/wiki/Real_Time_Streaming_Protocol)** should work on most devices natively, no specific configuration required, but usualy it does not ([#31](https://github.com/Cigaras/IPTV.bundle/issues/31), [#62](https://github.com/Cigaras/IPTV.bundle/issues/62)).

* **[RTMP](http://en.wikipedia.org/wiki/Real_Time_Messaging_Protocol)** rarely works, adding attribute [`protocol="rtmp"`](Playlist-structure-and-examples) in M3U file in #EXTINF line might help but not necessary.

* **[MMS](http://en.wikipedia.org/wiki/Microsoft_Media_Server)** did not work for me on any tested devises, but plug-in will try to play MMS videos over HTTP protocol.

* **[UDP](https://en.wikipedia.org/wiki/Multicast)** and **[RTP](https://en.wikipedia.org/wiki/Real-time_Transport_Protocol)** do not work, [udpxy](http://www.udpxy.com/index-en.html) or similar service is required to convert it to HTTP as suggested in issue [#32](https://github.com/Cigaras/IPTV.bundle/issues/32).

Keep in mind that all streams are unique and Plex will not be able to play all of them, not because of plug-ins fault but because of Plex players limitations mentioned above.