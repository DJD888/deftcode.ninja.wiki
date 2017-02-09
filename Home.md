Welcome to the deftcode.ninja wiki!
$ cp -r src/templates/dist/splash/default.html src/templates/dist/splash/mytemplate.html
$ node osjs config:set --name=build.dist.layout --value=mytemplate
$ node osjs build:core
