***To make this, you need very advanced skill.***

PWA for WordPress (PWA4WP) can defer PWA installarion by "Defer PWA installation" setting.

When you set "Defer PWA install" mode and PWA installation event is activated by browser, PWA4WP cancels this installation and saves this event object into the global variable "pwa4wp_installevent".<br>
And after, PWA4WP calls function "pwa4wp_open_install".<br>
To use your own PWA installation button, make the function named "pwa4wp_open_install" and use the variable "pwa4wp_installevent" to activate PWA installarion ( Add to Home Screen ).<br>
<br>
Even you can stop installation popup showing by this setting.<br>
Then just set to "Defer PWA install" and do nothing.<br>

***
### Sample


>I'll make sample soon, please wait. 

***
### Reference
Google Developer<br>
[https://developers.google.com/web/fundamentals/app-install-banners/](https://developers.google.com/web/fundamentals/app-install-banners/)

