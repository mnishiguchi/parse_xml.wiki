- [docs](http://ruby-doc.org/core-2.3.0_preview1/Hash.html#method-i-dig)
- Retrieves the value object corresponding to the each key objects repeatedly.

- [](https://makandracards.com/makandra/41180-ruby-2-3-brings-array-dig-and-hash-dig)

```rb
      # boz_property_data.dig("Property").size.times do |i|
      #   ap boz_property_data.dig("Property", i, "Information", "FacebookURL")
      # end
```