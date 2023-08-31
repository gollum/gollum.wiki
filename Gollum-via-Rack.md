You can also run gollum with any rack-compatible server by placing this `config.ru` file inside your wiki repository. This allows you to utilize any Rack middleware like Rack::Auth, OmniAuth, etc.

```ruby
#!/usr/bin/env ruby
require 'rubygems'
require 'gollum/app'

gollum_path = File.expand_path(File.dirname(__FILE__)) # CHANGE THIS TO POINT TO YOUR OWN WIKI REPO
wiki_options = {:universal_toc => false}
Precious::App.set(:gollum_path, gollum_path)
Precious::App.set(:default_markup, :markdown) # set your favorite markup language
Precious::App.set(:wiki_options, wiki_options)
run Precious::App
```

## The options hash

The options available for the `:wiki_options` hash mostly correspond to the arguments used when running gollum from the command line, but there are some small exceptions. Below is a list of the keys you can use to set gollum's options when running it as a Rack app.

```ruby
wiki_options = {}
wiki_options[:css] = true # Equivalent to --css
wiki_options[:js] = true # Equivalent to --js
wiki_options[:template_dir] = path # Equivalent to --template-dir
wiki_options[:page_file_dir] = path # Equivalent to --page-file-dir
wiki_options[:gollum_path] = path # Equivalent to ARGV
wiki_options[:ref] = ref ## Equivalent to --ref
wiki_options[:repo_is_bare] = true # Equivalent to --bare
wiki_options[:allow_editing] = false # # Equivalent to --no-edit
wiki_options[:live_preview] = true # Equivalent to --live-preview
wiki_options[:allow_uploads] = true # Equivalent to --allow-uploads
wiki_options[:per_page_uploads] = true # When :allow_uploads is set, store uploads under a directory named after the page, as when using --allow-uploads page
wiki_options[:mathjax] = true # Equivalent to --mathjax
wiki_options[:mathjax_config] = source # Equivalent to --mathjax-config
wiki_options[:user_icons] = source # Equivalent to --user-icons
wiki_options[:show_all] = true # Equivalent to --show-all
wiki_options[:collapse_tree] = true # Equivalent to --collapse-tree
wiki_options[:h1_title] = true # Equivalent to --h1-title
```

## The `--base-path` option

The `--base-path` option has no equivalent in the options hash. This is because base path is implemented as a piece of middleware. If you want to use `base_path` with your `config.ru` setup, use the `Precious::MapGollum` class instead of `Precious::App` as your `app`:

```ruby
# config.ru
require 'rubygems'
require 'gollum/app'

sub_dir = 'my-www-sub-folder'

Precious::App.set :wiki_options, { base_path: sub_dir } # this does nothing but helps remembering this setting

run Precious::MapGollum.new(sub_dir)
```

# Setting author info and commit notes using middleware

You can customize the author info (name and email) used to save commits, as well as adding [git notes](https://git-scm.com/docs/git-notes) to commits, inside a Rack middleware. To do this, your middle ware needs to modify the `session` Hash inside the Rack request as illustrated below:

```ruby
session['gollum.author'] = {
  :name => "Bilbo",
  :email => "bilbo@shire.org",
}
session['gollum.note'] = "My commit note"
```

Note that authentication solutions like OmniGollum and gollum-auth (see [here](https://github.com/gollum/gollum/wiki#authentication)) offer support for setting author info out of the box.

You could also use the Sinatra `before` method inside a `config.ru` or `config.rb` to set author info and commit notes:

```ruby
class Precious::App
    before do
        session['gollum.author'] = {
            :name => "Bilbo",
            :email => "bilbo@shire.org",
        }
        session['gollum.note'] = "My commit note"
    end
end
```
