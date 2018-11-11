Gollum uses the `github-markup` gem to render the various supported markup formats. By overriding some of `github-markup`'s constants, you can use custom gems for rendering that aren't supported out of the box. To do this, start gollum with the `--config` option and add the overriding code to your `config.rb`. Some examples below.

# Custom markdown rendering gems

By default, `github-markup` supports a number of markdown rendering gems, which each have their own specific syntax and features. See [here](https://github.com/github/markup/blob/master/lib/github/markup/markdown.rb) for a list. Gollum comes with the `kramdown` gem out of the box, and that will be used unless you have installed one of the other gems that `github-markup` supports.

## Using MultiMarkdown

You can use the `rmultimarkdown` [gem](https://github.com/tillsc/multi_markdown) to use [MultiMarkdown](https://fletcherpenney.net/multimarkdown/) syntax as follows:
* First, `gem install rmultimarkdown`
* Then, add to your `config.rb`:

```ruby
require 'rmultimarkdown'
module Gollum
  class Markup
    mmd = proc { |content|
     MultiMarkdown.new(content).to_html
    }
    GitHub::Markup::Markdown::MARKDOWN_GEMS['rmultimarkdown'] = mmd
    GitHub::Markup::Markdown::MARKDOWN_GEMS.delete('kramdown') # You may want to disable support for kramdown to ensure that rmultimarkdown is actually used
  end
end
```