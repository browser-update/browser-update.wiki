# Configure browser versions to notify

By passing the associative array "notify" you can specify the versions to notify:
e.g. 

```javascript
$buoop = {
    notify:{e:16,f:58,o:51,o_a:45,s:11,c:64,y:18.1,v:1.14,uc:11.5,samsung:7.0}
}
```
Key| Browser | Note
--- | --- | ---
e | Edge | Falls back to value specified in "i" when omitted
i | Internet Explorer | Falls back to value specified in "e" when omitted
c | Chrome
f | Firefox
o | Opera
s | Safari
c | Chrome
y | Yandex Browser
v | Vivaldi
uc | UC Browser
ios | iOS browser | Falls back to "s" when omitted
samsung | Samsung Internet (Android) 

You can omit the configuration and it will fall back to a default. 