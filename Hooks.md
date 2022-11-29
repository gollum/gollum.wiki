Gollum also supports hooks: pieces of code, written by you, that are run when specific events occur. Gollum Hooks exist for the following events:

* `:post_wiki_initialize`
  * Ran immediately after the wiki is first setup.
  * `wiki` object is provided in the block (see example below).
* `:post_commit`
  * ran immediately after each commit -- so a page creation, edit, file upload, etc.
  * `Committer` object and SHA of the commit are provided to the block (see example below).

You can register multiple Hooks (i.e. multiple blocks of code to be ran) for each event. To register a Hook, add e.g. the following to your [[config.rb|Sample-config.rb]] (and don't forget to enable `--config`):

```ruby
Gollum::Hook.register(:post_wiki_initialize, :print_info_hook) do |wiki|
  puts "You can execute any ruby code here, like printing information on the wiki object that has just been initialized: #{wiki}."
end
```

Below are some examples of typical use cases.

# Gollum hooks to run standard git commit hooks

You can define a hook to trigger one of the [git hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) in your repository:

```ruby
Gollum::Hook.register(:post_commit, :hook_id) do |committer, sha1|
  system('/path/to/wiki/.git/hooks/post-commit')
end
```

# Synchronizing with remote repo

```ruby
Gollum::Hook.register(:post_commit, :hook_id) do |committer, sha1|
  committer.wiki.repo.git.pull('origin', committer.wiki.ref)
  committer.wiki.repo.git.push('origin', committer.wiki.ref)
end
```