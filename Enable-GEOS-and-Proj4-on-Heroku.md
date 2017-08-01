If you need GEOS and proj.4 extensions on Heroku, you need to install those libraries via the `heroku-buildpack-apt` buildpack.

You need to add a file called `Aptfile` at the root of your repository with the following content:

```
libproj-dev
libgeos-dev
```

Make sure it ends with a newline.

Then you just need to add the heroku-buildpack-apt buildpack at the proper position:

```
$ heroku buildpacks:add --index 1 https://github.com/heroku/heroku-buildpack-apt
```

Ref: http://www.diowa.com/blog/heroku/2017/08/01/using-rgeo-with-geos-on-heroku-with-apt-get

If you want to build GEOS and Proj4 binaries on Heroku by yourself, take a look at this blog post: http://www.diowa.com/blog/heroku/2017/08/01/compile-libraries-on-heroku-with-vesuvius
