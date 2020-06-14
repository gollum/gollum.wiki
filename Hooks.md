Gollum also supports hooks.

# Custom gollum hooks

# Gollum hooks to run standard git commit hooks

```ruby
Gollum::Hook.register(:post_commit, :hook_id) do |committer, sha1|
  system('/path/to/wiki/.git/hooks/post-commit')
end
```