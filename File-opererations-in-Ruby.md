## Read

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

#### Reading multiple files

```rb
def all_feed_xml_files
  pattern   = File.join(Dir.pwd, "test", "fixtures", "files", "feed_*.xml")
  filenames = Dir.glob(pattern)

  [].tap do |xml_files|
    filenames.each do |file|
      xml_files << File.read(file)
    end
  end
end
```

#### Reading JSON

- [Stackoverflow: Unable to parse JSON because of invisible characters](http://stackoverflow.com/a/26399045/3837223)

```rb
  let(:properties) do
    data = File.read("#{Rails.root}/test/fixtures/files/feed_b_property.json")
    # http://stackoverflow.com/a/26399045/3837223
    JSON.parse(data.encode("ASCII",{:undef=>:replace,:replace=>""}))
  end
```


## Write

```rb
# Convert xml to hash using ActiveSupport::XMLConverter
hash = Hash.from_xml(xml)

# Extract desired info from the resulting hash.
info_hash = hash["PhysicalProperty"]["Property"]
# ap info_hash

# Convert the info to JSON
info_json = info_hash.to_json

# Write the info to a new file.
destination = "tmp.json"
path = File.join(FILE_DIR, destination)
File.write(path, info_json)
```

```rb
def save_to_file(data, destination) 
  path = File.join(dir, destination)
  File.write(path, data)
end
```