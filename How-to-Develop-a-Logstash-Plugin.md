Jruby:


Bundler:

http://bundler.io/

Gems:

https://rubygems.org/


How to install jar dependencies:

edit Jarfile
```
jar 'com.maxmind.geoip2:geoip2', '2.5.0'
```

```
# jars will be downloaded in vendor folder
$ lock_jars --vendor-dir vendor
```