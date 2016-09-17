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