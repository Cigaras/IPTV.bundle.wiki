### Playlist ###

Sample playlist is located in *IPTV.bundle\Content\Resources\playlist.m3u*, you can specify other file name in preferences, but You can not specify a path outside resources folder because Plex prohibits it. Remote playlist is also supported, You just need to specify a direct link to it, with http part included. Playlist should be encoded in **[UTF-8](http://en.wikipedia.org/wiki/UTF-8) without [BOM](http://en.wikipedia.org/wiki/Byte_order_mark)**, I recommend using [Notepad++](http://notepad-plus-plus.org/) to check and convert if needed.

Included sample playlist is for testing purposes only, some streams might be dead by now, here is a short list of resources to get started, however please keep in mind, I am not associated with them and not responsible for their content, try it at Your own risk:
  * [FreeTuxTv.net](http://database.freetuxtv.net)
  * [Google.com](http://lmgtfy.com/?q=iptv+m3u)

To force playlist reload You need to set automatic M3U reload time to "never" in plug-ins preferences and restart the server or wait for playlist to reload automatically on set time.

### Attributes ###

Playlist supports additional attributes that can be optionally defined in line after #EXTINF:0 and before the name of the media:
  * `tvg-id` - used to identify channel in [XMLTV](Program-guide);
  * `tvg-name` - alternative way to identify channel by name in [XMLTV](Program-guide);
  * `tvg-logo` or `logo` - stream logo or icon, can use remote media (url must include http part) or stored images from _\IPTV.bundle\Content\Resources_ folder (file name must include extension);
  * `art` - stream background art, works same as logo;
  * `group-title` - category name (for a channel to be visible in multiple categories [just make a copy of an entry in the playlist with different category name](https://github.com/Cigaras/IPTV.bundle/issues/60));
  * `group-logo` - category logo, only counts what is defined in first line where specific category is first time spotted, that means if You have two channels with same category name, logo and art supplied in first line of those two will be used;
  * `group-art` - category background art, works same as group-logo.

Attribute value must be surrounded by quotation marks like this:
```
#EXTM3U
#EXTINF:0 tvg-id="Cartoon Network" tvg-logo="icon-default.png" group-title="Cartoons" group-logo="icon-folder.png",Cartoon Network
http://192.168.1.1:1111/udp/224.3.3.112:1234
#EXTINF:-1 tvg-logo="http://www.lyngsat-logo.com/hires/mm/mtv_dance_us.png" group-title="Music",MTV Dance
http://192.168.1.1:1111/udp/224.3.3.113:1234
```
See included [sample playlist](https://github.com/Cigaras/IPTV.bundle/blob/master/Contents/Resources/playlist.m3u) for a bigger example.

### Advanced attributes ###

It is possible to define a specific [protocol](https://en.wikipedia.org/wiki/Streaming_media#Protocols), [audio codec](https://en.wikipedia.org/wiki/Audio_codec), [video codec](https://en.wikipedia.org/wiki/Video_codec) and [container](https://en.wikipedia.org/wiki/Digital_container_format#Multimedia_container_formats) using respective M3U attributes `protocol`, `audio_codec`, `video_codec` and `container`. Possible values could be found in file [_\Plex\Plex Media Server\Resources\Plug-ins-...\Framework.bundle\Contents\Resources\Versions\2\Python\Framework\api\constkit.py_](https://forums.plex.tv/discussion/comment/1379420/#Comment_1379420), however some users report other values that are very useful for iOS devices ([issue #81](https://github.com/Cigaras/IPTV.bundle/issues/81#issuecomment-354712742)).

It is also possible to define a specific [user agent](https://en.wikipedia.org/wiki/User_agent) string for a stream using attribute `user_agent` that would be used instead of the default one or the one defined in [preferences](Preferences).

Another advanced attribute is [`optimized_for_streaming`](https://forums.plex.tv/discussion/comment/1379420/#Comment_1379420). It is meant to override 17th option in [preferences](https://github.com/Cigaras/IPTV.bundle/wiki/Preferences). When set to `1` it says Plex to play stream directly without transcoding and `0` should force it to transcode disregarding [Direct Play and Direct Stream settings](https://github.com/Cigaras/IPTV.bundle/wiki/Compatibility-and-limitations).

### [Directives](https://en.wikipedia.org/wiki/M3U#Extended_M3U) ###

  * `#EXTM3U` - File header. Must be the first line of the file.
  * `#EXTINF` - Stream information, including runtime that has no effect but is required, any of the attributes listed [above](Playlist-structure-and-examples#attributes) and a title (example is provided [above](Playlist-structure-and-examples#attributes)).
  * [`#EXTIMPORT`](https://github.com/Cigaras/IPTV.bundle/pull/85) - Used to import entries from other playlist ([sample](https://gist.github.com/myso-kr/360aee90e5f904b8d54b1eca06445bed)).
  * [`#EXTGRP`](https://github.com/Cigaras/IPTV.bundle/issues/91) - Might be used instead of [`group-title`](Playlist-structure-and-examples#attributes) attribute.
  * [`#EXTVLCOPT:http-user-agent`](https://github.com/Cigaras/IPTV.bundle/issues/164) - Might be used instead of [`user_agent`](Playlist-structure-and-examples#attributes) attribute.
  * Any other comments starting with `#` (like [`#EXTVLCOPT`](https://github.com/Cigaras/IPTV.bundle/issues/74)) can be present in playlist, but will have no effect on playlist or playback.

Read further for more information about [supported protocols and required configurations](Supported-protocols).