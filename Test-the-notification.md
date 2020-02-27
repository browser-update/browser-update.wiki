Here you can find more detailed information how to test and debug the browser-update.org notification.

# Problem: The message is not shown in a browser as expected.

Most probably the message does show up, but you missed it and the next time you reload the page  it is not shown, because by default the message only appears every 24 hours once in order not to annoy visitors. (this can be [configured](https://browser-update.org/customize.html) with the `reminder` option). This is done by setting a cookie (non-tracking!!) that the user already has seen the message. 

## Ignore the cookie

To ignore this "bar already shown"-cookie you can append `#ignorecookie-bu` to your page url and reload the page. This should show the notification.

## Get more information why the notification is shown or not

If the bar still does not show up more detailed information can be gained from appending `#test-bu` to the url, e.g. [http://browser-update.org/#test-bu]).

This always shows the message and additionally some debug information like:
> Browser Notification Debug-Mode (v3.3.13)
>
> Browser would normally be notified: false
>
> Browser info
>
> is_latest:true, is_insecure:false, other:false, no_device_update:false, cookie set:false