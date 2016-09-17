```rb
require 'open-uri'
properties = open("db/feeds/parsed_feed_example.json") { |io| io.read }
```

```rb
File.open("db/feeds/property.json", 'w') { |file| file.write(@property_hash.to_json) }
```

```rb
# Check currently working directory.
puts "Dir.pwd: #{Dir.pwd}"

# Read an example xml data.
xml = open("#{Dir.pwd}/test/fixtures/files/bozzuto.xml") { |io| io.read }
```

```rb
# Check currently working directory.
puts "Dir.pwd:  #{Dir.pwd}"

# The path to the 'files' directory
FILE_DIR = "#{Dir.pwd}/test/fixtures/files"

# The absolute path to the source XML file.
filename = "ash_a.xml"
path     = File.join(FILE_DIR, filename)
puts "path: #{path}"

# Read that file.
xml = File.read(path)
```