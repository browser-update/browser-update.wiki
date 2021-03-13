This is more detailed documentation on configuring the browser-update.org notification script in addition to the
[Customize and Test documentation page](http://browser-update.org/customize.html).

# Configure browser versions to notify

By passing the object "required" you can specify the versions to notify:
e.g. 

```javascript
$buoop = {
    required:{
        e:16,
        f:58,
        o:51,
        o_a:45,
        s:-1,
        c:"67.0.3396.12",
        y:18.1,
        v:"1.10",
        uc:11.5,
        samsung:7.0
    }
}
```

This means for example that Firefox ("f") 58 is required on the site and all versions before 58 (<58) will be notified.

Negative numbers specify how many versions behind the latest version are required.

E.g. s:-1 means Safari version 10.1 is needed if latest version ist 11.1

0 means the latest version is needed.

## Browsers

Key| Browser | Note
--- | --- | ---
e | Edge | Falls back to value specified in "i" when omitted
i | Internet Explorer | Falls back to value specified in "e" when omitted
c | Chrome
f | Firefox
o | Opera
o_a | Opera (Android)
s | Safari
y | Yandex Browser
v | Vivaldi
uc | UC Browser
ios | iOS browser | Falls back to "s" when omitted
samsung | Samsung Internet (Android) 

You can omit the configuration and it will fall back to a default. 

Version history comparison uses "semantic version" comparison:
e.g.
"2.10">"2.1"

Use quotes around the version to clarify that 2.10 is not 2.1

You can also notify build versions:
Be sure to use quotes in this case as it is no valid floating point number 
e.g c:"67.0.3396.12"

## Notifying "insecure" browsers
The option `insecure: true` means that all browser that are severely insecure get notified.
"Severely insecure" means that the browser has security issues that allow remote code execution and similar stuff, and that they are being actively exploited on the internet.

Currently [these browsers are marked as insecure](https://browser-update.org/browsers-marked-as-insecure.html).

## Notifying "unsupported" browsers
The option `unsupported: true` means that additionally to the browsers you set, also all browser versions that are not supplied with updates by the vendor any more get notified.
Usually this is all but the latest version of the browser. Exceptions are Internet Explorer 11 and Firefox Long term support releases, which are still supported but are not the latest version. 

# Custom text

You can use a custom text message by specifying the parts of the message that get presented to users:

```javascript
$buoop = {
    text: {
       'msg':'Your web browser ({brow_name}) is out of date.',
       'msgmore': 'Update your browser for more security, speed and the best experience on this site.', 
       'bupdate': 'Update browser', 
       'bignore': 'Ignore',
       'remind': 'You will be reminded in {days} days.',
       'bnever': 'Never show again'  
    }
}
```

![](https://browser-update.org/static/img/bar-screenshot.png)
![](https://browser-update.org/static/img/bar-screenshot-never-show.png)

## Different messages depending on browser

If you want to have a message for a special browser use `text_for_x` where `x` is the id of the browser (see [Browsers](#Browsers))

This will for example show a different message for Internet Explorer
```javascript
$buoop = {
    text_for_i: {
       'msg':'Your browser ({brow_name}) is so damn old! Internet Explorer is not supported anymore.',
       'msgmore': 'Update your browser as soon as possible to use this site.'
    }
}
```