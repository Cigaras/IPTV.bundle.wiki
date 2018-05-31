### Compatibility and limitations ###

**This plug-in does not play videos by itself - it only reads the m3u file and passes information to Plex Media Server in a format understandable to it. Server then processes information, does some magic and passes the video to a Plex Player that shows the picture to You.**

By default Plex Media Server [does](http://forums.plex.tv/discussion/84637/problems-getting-live-http-stream-into-channel) [not](https://forums.plex.tv/discussion/comment/475261#Comment_475261) transcode live streams and leaves this job to players, however players usually have limited capabilities and often will not be able to play the stream by themselves. In some players it is possible to **switch [Direct Play and Direct Stream](https://support.plex.tv/hc/en-us/articles/200250387-Streaming-Media-Direct-Play-and-Direct-Stream) off** and then server will do the heavy lifting.

If You are the unlucky user without mentioned options then in plug-ins [preferences](https://github.com/Cigaras/IPTV.bundle/wiki/Preferences) there is an option [Optimized for streaming](https://github.com/Cigaras/IPTV.bundle/wiki/Preferences) - switching this off [might force PMS to transcode everything](https://forums.plex.tv/discussion/comment/828497/#Comment_828497) even when Direct Play and Direct Stream options are unavailable, however there is no [documentation](https://forums.plex.tv/discussion/172923/plugin-development-documentation) available for this MediaObject property and I can not confirm that it works the way I imagine it.

You can also try running a dedicated transcoding service and get Your streams in [preferable format](https://forums.plex.tv/discussion/comment/539331#Comment_539331), [VODServer](http://vodserver.sourceforge.net/) might be a good and free example for Windows.

One more flaw of this plug-in is that it has no control over audio tracks if stream has multiple. Some players can change the track, some can not, but plug-in can not pre-define one and I have [no solution](https://forums.plex.tv/discussion/85178) at the moment.

### Supported protocols ###

* **[HTTP](http://en.wikipedia.org/wiki/HTTP_Live_Streaming)** should work on most devices natively, no specific configuration required.

* **[RTSP](http://en.wikipedia.org/wiki/Real_Time_Streaming_Protocol)** should work on most devices natively, no specific configuration required, but usually it does not ([#31](https://github.com/Cigaras/IPTV.bundle/issues/31), [#62](https://github.com/Cigaras/IPTV.bundle/issues/62)). As of version [2.0.x](https://github.com/Cigaras/IPTV.bundle/releases) it is possible to define specific protocol with some [advanced attributes](https://github.com/Cigaras/IPTV.bundle/wiki/Playlist-structure-and-examples#advance-attributes), however according to [Plex Framework](https://forums.plex.tv/discussion/comment/1379420/#Comment_1379420) [RTSP](https://en.wikipedia.org/wiki/Real_Time_Streaming_Protocol) is not a valid option, possible options are [DASH](https://en.wikipedia.org/wiki/Dynamic_Adaptive_Streaming_over_HTTP), HTTP, [HLS](https://en.wikipedia.org/wiki/HTTP_Live_Streaming) and [RTMP](https://en.wikipedia.org/wiki/Real-Time_Messaging_Protocol).

* **[RTMP](http://en.wikipedia.org/wiki/Real_Time_Messaging_Protocol)** rarely works, adding attribute [`protocol="rtmp"`](Playlist#attributes) in M3U file in #EXTINF line might help but not necessary.

* **[MMS](http://en.wikipedia.org/wiki/Microsoft_Media_Server)** did not work for me on any tested devises, but plug-in will try to play MMS videos over HTTP protocol.

* **[UDP](https://en.wikipedia.org/wiki/Multicast)** and **[RTP](https://en.wikipedia.org/wiki/Real-time_Transport_Protocol)** do not work, [udpxy](http://www.udpxy.com/index-en.html) or similar service is required to convert it to HTTP as suggested in issue [#32](https://github.com/Cigaras/IPTV.bundle/issues/32).

Keep in mind that all streams are unique and Plex will not be able to play all of them, not because of plug-ins fault but because of Plex players limitations mentioned above.