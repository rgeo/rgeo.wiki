If you need GEOS and PROJ extensions on Heroku, you need to install those libraries through a buildpack. 

### Option 1: Use heroku-buildpack-apt

[heroku-buildpack-apt](https://elements.heroku.com/buildpacks/heroku/heroku-buildpack-apt) is an official buildpack supported by Heroku.

You need to create a file called `Aptfile` at the root of your repository with the following content:

```
libproj-dev
libgeos-dev
```

Make sure the file ends with a newline.

Then you just need to add the [heroku-buildpack-apt buildpack](https://elements.heroku.com/buildpacks/heroku/heroku-buildpack-apt) at the proper position:

```
$ heroku buildpacks:add --index 1 https://github.com/heroku/heroku-buildpack-apt
```

If your Heroku environment has a config variable named `LD_LIBRARY_PATH`, please unset that.

Ref: http://www.diowa.com/blog/heroku/2017/08/01/using-rgeo-with-geos-on-heroku-with-apt-get

### Option 2: Use heroku-buildpack-vendorbinaries

Apt packages often contain older version of the libraries, so you may be interested in something
newer or in compiling the master branch by yourself.

You can find latest GEOS and PROJ binaries built for Heroku at [Vesuvius: a Vulcan replacement](https://vesuvius.herokuapp.com/)

Then you can use [heroku-buildpack-vendorbinaries](https://github.com/diowa/heroku-buildpack-vendorbinaries) buildpack, which is very similar to `heroku-buildpack-apt`.

The example provided at [heroku-buildpack-vendorbinaries' readme](https://github.com/diowa/heroku-buildpack-vendorbinaries#example), contains information about this very same use case.

Ref: http://www.diowa.com/blog/heroku/2017/08/01/compile-libraries-on-heroku-with-vesuvius

