1. Locate your Plex Media Server data directory ([Where is the Plex Media Server data directory located?](https://support.plex.tv/articles/202915258-where-is-the-plex-media-server-data-directory-located/))
2. Delete following folders and files (names will differ if you did [rename your IPTV.bundle](How-to-install-IPTV.bundle-multiple-times)):
   ```
   Plug-ins\IPTV.bundle\*
   Plug-in Support\Caches\com.plexapp.plugins.iptv\*
   Plug-in Support\Data\com.plexapp.plugins.iptv\*
   Plug-in Support\Preferences\com.plexapp.plugins.iptv.xml
   ```