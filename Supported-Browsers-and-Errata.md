Fully supported browsers (in order of recommendation):

  - Iridium Browser 39 or later
  - Chromium 34 or later
  - Google Chrome 34 or later
  - Spreed.ME Desktop 0.7 or later
  - Firefox 36

Partially supported browsers (results vary and all untested):

  - Firefox 22 or later
  - Opera 21 or later
  - Google Chrome for Android 30 or later
  - Firefox Mobile for Android 24 or later

If you have issues upgrade to one of the fully supported browsers
above and try again.

No longer supported browsers:

  - Google Chrome 34 or lower
  - Chromium 34 or lower
  - Opera 20 or lower
  - Firefox 33 or lower

These browser have old incompatible WebRTC implementations and do
not work for various reasons.


Errata / known issues (newest first):

  - Firefox can only grab 4:3 resolution from the camera. Videos will be
    zoomed in client side to 16:9 ratio.
  - Chat data and buddy data including image blob URLs are never released
    for peers which you have created a chat session before.
  - File upload unshare events are not visible on the peers.
  - Firefox does not support to change the video frame rate from
    Javascript (default of 30 can be changed in about:flags
    media.navigator.*).
  - Firefox has no support to change the video resolution from Javacript
    (default of 640x480 can be changed in about:flags media.navigator.*)
  - Blackberry is not supported (all versions).
  - Internet Explorer is not supported (all versions).
  - Safari is not supported (all versions).
