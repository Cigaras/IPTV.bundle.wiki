### Supported protocols ###

* **[HTTP](http://en.wikipedia.org/wiki/HTTP_Live_Streaming)** should work on most devices natively, no specific configuration required.

* **[RTSP](http://en.wikipedia.org/wiki/Real_Time_Streaming_Protocol)** should work on most devices natively, no specific configuration required, but usualy it does not ([#31](https://github.com/Cigaras/IPTV.bundle/issues/31), [#62](https://github.com/Cigaras/IPTV.bundle/issues/62)).

* **[RTMP](http://en.wikipedia.org/wiki/Real_Time_Messaging_Protocol)** rarely works, adding attribute [`protocol="rtmp"`](Playlist-structure-and-examples) in M3U file in #EXTINF line might help but not necessary.

* **[MMS](http://en.wikipedia.org/wiki/Microsoft_Media_Server)** did not work for me on any tested devises, but plug-in will try to play MMS videos over HTTP protocol.

* **[UDP](https://en.wikipedia.org/wiki/Multicast)** and **[RTP](https://en.wikipedia.org/wiki/Real-time_Transport_Protocol)** do not work, [udpxy](http://www.udpxy.com/index-en.html) or similar service is required to convert it to HTTP as suggested in issue [#32](https://github.com/Cigaras/IPTV.bundle/issues/32).

Keep in mind that all streams are unique and Plex will not be able to play all of them, not because of plug-ins fault but because of Plex players limitations (read [Compatibility and limitations](Compatibility-and-limitations)).