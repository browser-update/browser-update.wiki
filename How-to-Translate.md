An introduction on how to translate browser-update.org

Browser-update.org can be translated using [gettext](http://en.wikipedia.org/wiki/Gettext) tools.

You can translate the following files:
  * highest priority: [update.pot](https://github.com/browser-update/browser-update/blob/master/lang/update.pot) for the notification and the update page (so everything a normal user who needs to update its browser sees) [page](https://browser-update.org/update-browser.html).
  * medium priority: [site.pot](https://github.com/browser-update/browser-update/blob/master/lang/site.pot) for the rest of the page, with explanations about the project browser-update and so on. [page](https://browser-update.org/index.html).
  * optional: [customize.pot](https://github.com/browser-update/browser-update/blob/master/lang/customize.pot) the page explaining how to customize [page](https://browser-update.org/customize.html)

To translate the template(s) into your language, you need to load it in a .po file editor, like [Poedit](http://www.poedit.net/) or [Gorm](http://gorm.po.dk/)


After you've created the .po file for your language, create a pull request or [just send it to us](http://browser-update.org/contact.html). 

Also send the *name of your language* that should appear in the menu on the site.


The .po files for already started translations can be found [here](https://github.com/browser-update/browser-update/tree/master/lang).
