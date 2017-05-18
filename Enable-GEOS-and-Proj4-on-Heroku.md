You may experience difficulties when using RGeo >= 0.5.0 on Heroku if you need GEOS and/or Proj4 support.

The following buildpacks could help you:
* https://github.com/diowa/heroku-buildpack-rgeo-prep
* https://github.com/cyberdelia/heroku-geo-buildpack

If you want to build GEOS and Proj4 binaries on Heroku by yourself, take a look at this blog post: http://www.diowa.com/blog/heroku/2016/02/26/using-rgeo-with-geos-on-heroku