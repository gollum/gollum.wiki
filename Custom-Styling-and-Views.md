# Using `custom.css` and the `--css` flag

You can add custom styling to gollum by adding CSS to a `custom.css` file in gollum's root. Use gollum's `--css` flag to load this file, or, if you are running gollum as a Rack app, set `wiki_options[:css] = true`. Note that `custom.css` *must be committed to the repository for this to take effect*.

As an example (5.x only), consider changing the widths of the page body and sidebar and changing the bullet style to squares.

```css
.container-lg {
  max-width: 90%;
}

#sidebar-content {
  width: 17%;
}

ul {
  list-style-type: square;
}
```

# Changing the sidebar position

By default, the sidebar is positioned to the right of the page. To move the sidebar to the left, simply add the following to the `wiki_options` hash: `wiki_options[:sidebar] = :left`.


# Customizing views

Though most custom styling can be achieved using `custom.css`, sometimes you may want full control over the elements in the pages. For this, you can copy all the mustache templates from gollum to a location of your choosing, modify the templates, and use the `--template-dir [PATH]` directive to point gollum to your custom views.