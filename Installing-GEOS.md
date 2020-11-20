To better use RGeo, you will need to install [GEOS].

## What is [GEOS] ?

[GEOS] is a C++ port of the Java [JTS Topology Suite][jts]. Those are libraries that aims to help you with geometry usage.

## Why do I need it, since I use RGeo ?

RGeo has a bit of ruby implemetation for some methods (for instance `Polygon#contains?`), however, the ruby implementation lacks most of the methods [GEOS] can give. Moreover, the performances given by a C++ library are much better than a Ruby gem. Here's a simple benchmark that should convince you:

```ruby
# frozen_string_literal: true

require "benchmark/ips"
require "net/http"
require "rgeo"
require "rgeo-geojson"

# Install GEOS to run this benchmark.
exit 1 unless RGeo::Geos.capi_supported?

# https://github.com/gregoiredavid/france-geojson/blob/master/departements/38-isere/departement-38-isere.geojson
geojson = Net::HTTP.get(URI("https://raw.githubusercontent.com/gregoiredavid/france-geojson/master/departements/38-isere/departement-38-isere.geojson"))

ffi_factory   = RGeo::Cartesian.preferred_factory(native_interface: :ffi)
capi_factory  = RGeo::Cartesian.preferred_factory
ruby_factory  = RGeo::Cartesian.simple_factory
ffi_geometry  = RGeo::GeoJSON.decode(geojson, geo_factory: ffi_factory).geometry
capi_geometry = RGeo::GeoJSON.decode(geojson, geo_factory: capi_factory).geometry
ruby_geometry = RGeo::GeoJSON.decode(geojson, geo_factory: ruby_factory).geometry
ffi_point     = ffi_factory.point(5.72662, 45.18203)
capi_point    = capi_factory.point(5.72662, 45.18203)
ruby_point    = ruby_factory.point(5.72662, 45.18203)

Benchmark.ips do |x|
  x.report("with CAPI GEOS") { capi_geometry.contains?(capi_point) }
  x.report("with FFI GEOS") { ffi_geometry.contains?(ffi_point) }
  x.report("simple ruby") { ruby_geometry.contains?(ruby_point) }

  x.compare!
end
```

<details>

<summary> Result for a MacBook pro 1,4 GHz Quad-Core Intel Core i5 </summary>

```
Warming up --------------------------------------
      with CAPI GEOS   567.300k i/100ms
       with FFI GEOS    73.764k i/100ms
         simple ruby   101.000  i/100ms
Calculating -------------------------------------
      with CAPI GEOS      5.671M (± 0.9%) i/s -     28.365M in   5.002353s
       with FFI GEOS    732.590k (± 1.7%) i/s -      3.688M in   5.035920s
         simple ruby    963.703  (± 4.9%) i/s -      4.848k in   5.043617s

Comparison:
      with CAPI GEOS:  5670783.7 i/s
       with FFI GEOS:   732589.6 i/s - 7.74x  (± 0.00) slower
         simple ruby:      963.7 i/s - 5884.37x  (± 0.00) slower
```
</details>

## How do I install GEOS ?

Depending on your OS, use the more convenient packager manager.

```bash
# Mac OS
brew install geos
# Ubuntu
apt-get install libgeos-dev
...
```

See https://trac.osgeo.org/geos#Binaries for more possibilities.

You can then check in an irb session that it is correctly binded to your `rgeo` gem:

```ruby
require "rgeo"

puts "Yay" if RGeo::Geos.capi_supported?
```

If you need to install it on heroku, [there is a dedicated wiki page](https://github.com/rgeo/rgeo/wiki/Enable-GEOS-and-Proj4-on-Heroku).

[geos]: https://trac.osgeo.org/geos
[jts]: https://www.tsusiatsoftware.net/jts/main.html