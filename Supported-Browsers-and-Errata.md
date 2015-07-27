## Fully supported browsers (in order of recommendation)

- Iridium Browser 39 or later
- Chromium 34 or later
- Google Chrome 34 or later
- Spreed Desktop Caller 0.7 or later
- Firefox 38 or later

## Partially supported browsers (results vary and all untested)

- Firefox 34 or later
- Opera 21 or later
- Google Chrome for Android 30 or later
- Firefox Mobile for Android 24 or later

If you have issues upgrade to one of the fully supported browsers
above and try again.

## No longer supported browsers

 - Google Chrome 34 or lower
 - Chromium 34 or lower
 - Opera 20 or lower
 - Firefox 33 or lower

These browser have old incompatible WebRTC implementations and do not work for various reasons.

## Errata / known issues (newest first):

- Firefox renegotiation not implemented. Firefox will hang up when renegotiation would be required.
- Firefox does not support 16:9 ratio for non HD resolution. Videos
  will be zoomed in client side to 16:9 if not captured in 16:9.
- Chat data and buddy data including image blob URLs are never released
  for peers which you have created a chat session before.
- File upload unshare events are not visible on the peers.
- Blackberry is not supported (all versions).
- Internet Explorer is not supported (all versions).
- Edge is not supported (all versions).
- Safari is not supported (all versions).
