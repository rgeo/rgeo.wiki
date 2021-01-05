# What is a factory?

There are many ways to do geometry computation. For instance you could consider the earth as flat and use approximations, or consider it spherical and do harder computation for a more precise result. RGeo uses the [Factory method design pattern][factory_pattern-wikipedia] ([ELI5][factory_pattern-reddit]) to abstract this complexity. With that OOP pattern, you can just choose the factory you want once, and you'll be sure that you use only geographic computation correct within this factory's definition. Hence if you're coding a standard rails application, your code will look like that:

```ruby
# config/initializers/rgeo.rb
RGEO_FACTORY = RGeo::Cartesian.factory

# Somewhere in the code
some_polygon.contains?(RGEO_FACTORY.point(42.0, 42.0))
```

# How do I use any factory?

<!-- TODO: may be redundant with previous question -->
Using the factory design pattern is quite straightforward: just do never instanciate your objects with `new`, but rather use your factory to create an object.

# Which factories are available and which one may I choose?

<!-- NOTE: This list was initiated for RGeo 2.2.0 with the following ruby code

```ruby
require "rgeo"

factories = RGeo.constants.flat_map { |c|
  c = RGeo.const_get(c)
  c.methods.grep(/factory$/).map { |f| { mod: c, met: f } }
}.map { |mod:,met:|
  source, line = mod.method(met).source_location
  source = source[%r(lib/rgeo/.*)]
  invocation = "#{mod}.#{met}"
  link = "https://github.com/rgeo/rgeo/blob/v2.2.0/#{source}#L#{line}"

  "| [#{invocation}](#{link}) | TODO: usage summary |"
}

puts [
  "| Factory | Usage |",
  "| ------- | ----- |",
  *factories
]
```

-->

| Factory | Usage |
| ------- | ----- |
| [`RGeo::Geographic.spherical_factory`](https://github.com/rgeo/rgeo/blob/v2.2.0/lib/rgeo/geographic/interface.rb#L117) | TODO: usage summary |
| [`RGeo::Geographic.simple_mercator_factory`](https://github.com/rgeo/rgeo/blob/v2.2.0/lib/rgeo/geographic/interface.rb#L215) | TODO: usage summary |
| [`RGeo::Geographic.projected_factory`](https://github.com/rgeo/rgeo/blob/v2.2.0/lib/rgeo/geographic/interface.rb#L348) | TODO: usage summary |
| [`RGeo::Geos.factory`](https://github.com/rgeo/rgeo/blob/v2.2.0/lib/rgeo/geos/interface.rb#L178) | Force usage of Geos, with FFI or CAPI |
| [`RGeo::Cartesian.preferred_factory`](https://github.com/rgeo/rgeo/blob/v2.2.0/lib/rgeo/cartesian/interface.rb#L29) | Try to use Geos, but default to `RGeo::Cartesian.simple_factory` |
| [`RGeo::Cartesian.factory`](https://github.com/rgeo/rgeo/blob/v2.2.0/lib/rgeo/cartesian/interface.rb#L29) | An alias for `RGeo::Cartesian.preferred_factory` |
| [`RGeo::Cartesian.simple_factory`](https://github.com/rgeo/rgeo/blob/v2.2.0/lib/rgeo/cartesian/interface.rb#L107) | A pure Ruby implementation lacking most computation feature |

If you don't know the difference between those, then you should use `RGeo::Cartesian.preferred_factory`, and if you care about performances or you want to do computation, you should [install GEOS](https://github.com/rgeo/rgeo/wiki/Installing-GEOS).

[factory_pattern-wikipedia]: https://en.wikipedia.org/wiki/Factory_method_pattern
[factory_pattern-reddit]: https://www.reddit.com/r/explainlikeimfive/comments/lxbm2/eli5_factory_method_design_pattern/