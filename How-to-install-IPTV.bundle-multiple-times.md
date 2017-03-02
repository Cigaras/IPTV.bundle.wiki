1. Change directory name, lets say to `IPTV2.bundle`

2. Edit file [Info.plist](https://github.com/Cigaras/IPTV.bundle/blob/master/Contents/Info.plist#L6), find:
   ```
   <string>com.plexapp.plugins.iptv</string>
   ```
   change to:
   ```
   <string>com.plexapp.plugins.iptv2</string>
   ```

3. Edit file [\_\_init\_\_.py](https://github.com/Cigaras/IPTV.bundle/blob/master/Contents/Code/__init__.py#L21-L22), find:
  ```
  NAME = 'IPTV'
  PREFIX = '/video/iptv'
  ```
  change to:
  ```
  NAME = 'IPTV2'
  PREFIX = '/video/iptv2'
  ```

You have done it :)