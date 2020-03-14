# Using `custom.css` and the `--css` flag

You can add custom styling to gollum by adding CSS to a `custom.css` file in gollum's root. Use gollum's `--css` flag to load this file, or, if you are running gollum as a Rack app, set `wiki_options[:css] = true`. Note that `custom.css` *must be committed to the repository for this to take effect*.

As an example (5.x only), consider changing the width of the page body and sidebar and changing the bullet style to squares.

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

# Customizing views