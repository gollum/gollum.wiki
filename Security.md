## CUSTOM CSS/JS & MATHJAX CONFIG

In versions prior to 5.0, any user with edit-access to the wiki could change the `custom.css` and `custom.js` files, as well as the MathJax config. In 5.0, these special files have been locked down for editing, so they should now be safe to use (but still be aware that anyone who can edit these files through other means, e.g. through git access, will be able to change the functionality of the application).

## PAGE SANITIZATION

Gollum uses the [Loofah](https://github.com/flavorjones/loofah) gem to filter out any potentially insecure HTML. It uses Loofah's default whitelist for acceptable HTML5 tags and protocols for links, defined [here](https://github.com/flavorjones/loofah/blob/master/lib/loofah/html5/safelist.rb). You can change Loofah's behavior in you `config.rb`. See Loofah's documentation for help in overriding its default behavior.