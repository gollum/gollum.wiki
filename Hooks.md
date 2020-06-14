Gollum also supports hooks.

# Custom gollum hooks

# Gollum hooks to run standard git commit hooks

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