Master of bash or zsh? Share your tips here.

#### Take a look at the plugin changelog

needs elinks to browse HTML

```bash
wget -qO- http://api.wordpress.org/plugins/info/1.0/akismet|php -r '$seri=unserialize(stream_get_contents(STDIN)); echo $seri->sections["changelog"];'|elinks -force-html
```
