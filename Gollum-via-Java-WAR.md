The [latest Release](https://github.com/gollum/gollum/releases/) of Gollum will always contain a downloadable `gollum.war` file that can be directly executed on any system with a working Java installation:

`java -jar gollum.war -S gollum <your-gollum-arguments-here>`

This can be a simple and easy way to run Gollum on Windows systems, among others.

## Absolute paths issue

**Note: be sure to use absolute paths in Gollum arguments!**

Due to current limitations, any file paths you provide to the above `java` command must be provided *as absolute paths*. So for instance:

`java -jar gollum.war -S gollum --config /path/to/config.rb --ref main /path/to/wiki.local`

Just providing `config.rb` and `wiki.local` as relative paths will fail, because these will be [interpreted as relative paths relative to the `.war` archive's contents](https://github.com/gollum/gollum/issues/2057#issuecomment-2198623349).