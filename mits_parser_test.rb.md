```
#
# How to run this test:
#   bundle exec rake test TEST=test/feeds/mits_parser_test.rb
#

require 'test_helper'

require_relative "../../app/feeds/mits_parser.rb"
require_relative "../../app/feeds/mits_parser_helper.rb"

include MitsParserHelper

FILE_DIR = File.join(Dir.pwd, "test", "fixtures", "files")

# Utility method to save a piece of data to the specified file.
def save_to_file(data, destination)
  path = File.join(FILE_DIR, destination)
  File.write(path, data)
end


# ---
# ---


describe MitsParser do

  let(:all_feeds) do
    raw_rb = File.read("#{FILE_DIR}/all_mits_properties_data.rb")
    all_mits_properties_data = eval(raw_rb)
  end

  let(:properties) do
    properties_json = File.read("#{FILE_DIR}/feed_b_property.json")
    properties = JSON.parse(properties_json)
  end

  let(:property_hash) { properties.first }


  # =======================================================
  # Utility class methods
  # =======================================================


  describe ".dig(hash, path)" do

    describe "with a single property" do

      describe "for valid path" do
        it "traverses all the array elements if the location contains an array" do
          days     = dig(property_hash, ["Information", "OfficeHour", "Array", "Day"])
          expected = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
          assert_equal(expected, days   )

          open_times = dig(property_hash, ["Information", "OfficeHour", "Array", "OpenTime"])
          expected   = ["9:00 AM", "9:00 AM", "9:00 AM", "9:00 AM", "9:00 AM", "10:00 AM", "1:00 PM"]
          assert_equal(expected, open_times)
        end
      end

      describe "for nonexistent path" do
        subject { dig(property_hash, ["Hello", "konnichiwa"]) }

        it "returns an empty array" do
          assert_equal([], subject)
        end
      end
    end

    describe "with a collection of properties" do

      describe "for valid path" do
        subject { dig(properties, ["Array", "managementID"]) }

        it "returns an array of values that were found for each element" do
          assert_equal ["2785", "4583"], subject
        end
      end

      describe "for nonexistent path" do
        subject { dig(properties, ["Array", "inVaLidPaTh"]) }

        it "returns array of empty arrays" do
          assert_equal [[], []], subject
        end
      end
    end
  end


  describe ".dig_all(hash, *paths)" do

    describe "for multiple paths" do
      subject do
        dig_all(property_hash,
          ["File", "Array", "id"],
          ["File", "Array", "Type"],
        )
      end

      it "returns a hash of path => value" do
        expected = {
          file_arrayid: [
            "252047", "1275220", "252049", "1275221", "252051", "1275222", "252053", "1275224", "252055", "1275225", "252057", "1275226", "252059", "1275227", "252061", "1275228", "252063", "1275229", "252065", "1275230", "252067", "1275231", "259719", "1275234", "252069", "1275235", "252071", "1275237", "42608_1", "1185839", "42608_2", "1185844", "42608_3", "1185848", "42608_4", "1185847", "42608_5", "1185845", "42608_6", "1185846", "42608_7", "1185841", "42608_8", "1185850", "42608_9", "1185838", "42608_10", "1185834", "42608_11", "1185851", "42608_12", "3261828", "42608_13", "1185829", "42608_14", "1185830", "42608_15", "1185835", "42608_16", "1185837", "42608_17", "1185843", "42608_18", "1185842", "42608_19", "1185849", "42608_20", "1185833", "42608_21", "1185832", "42608_22", "1185831", "42608_23", "1185840", "42608_24", "3263410", "42608_25", "3263411"
          ],
          file_array_type: [
            "floorplan", "floorplan", "floorplan", "floorplan", "floorplan", "floorplan", "floorplan", "floorplan", "floorplan", "floorplan", "floorplan", "floorplan", "floorplan", "floorplan", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo", "photo"
          ]
        }

        assert_equal(expected, subject)
      end

      it "does not return nonexistent key" do
        refute subject.keys.include?("non_existent_key")
      end
    end

    describe "for a single paths" do
      subject do
        dig_all(property_hash,
          ["Policy", "Pet", "type"],
        )
      end

      it "returns a hash of path => value" do
        expected = {
          policy_pettype: "Cat"
        }
        assert_equal(expected, subject)
      end
    end
  end


  describe ".dig_or_default(hash, default_value, *paths)" do

    describe "when the specified path exists" do
      subject do
        dig_or_default(property_hash, "no value", %w(Identification Address Zip))
      end

      it "returns the value that was found" do
        assert_equal "20008", subject
      end
    end

    describe "when the specified path do not exist" do
      subject do
        dig_or_default(property_hash, "USA", %w(Identification Address Country))
      end

      it "returns the specified default value" do
        assert_equal "USA", subject
      end
    end
  end


  # =======================================================
  # Public interface
  # =======================================================


  describe ".parse_properties(feed_hash)" do

    let(:feed) { all_feeds[2] }
    let(:parsed_properties) { MitsParser.parse_properties(feed) }
    let(:parsed_property_hash) { parsed_properties[1] }

    let(:expected_parsed_properties) { eval(File.read("#{FILE_DIR}/expected_parsed_properties.rb")) }

    it "return an array of formatted properties hash" do
      assert parsed_properties.is_a?(Array)
      assert parsed_property_hash.is_a?(Hash)
      assert_equal(expected_parsed_properties, parsed_properties)
    end

    describe "the property hash" do
      it "has correct keys" do
        expected_keys = [
          :raw_hash,
          :floorplans,
          :unique_feed_identifiers,
          :longitude,
          :latitude,
          :names,
          :urls,
          :emails,
          :phones,
          :descriptions,
          :information,
          :office_hours,
          :photo_urls,
          :pet_policy,
          :promotional_info,
          :amenities,
          :utilities,
          :parking,
          :address,
          :city,
          :county,
          :state,
          :zip,
          :country,
          :po_box,
          :lease_length_min,
          :lease_length_max
        ]

        assert_equal(Set.new(expected_keys), Set.new(parsed_property_hash.keys))
      end
    end


    describe "unique_feed_identifiers" do
      let(:unique_feed_identifiers) { parsed_property_hash[:unique_feed_identifiers] }

      it "is a hash of unique_feed_identifiers" do
        assert(unique_feed_identifiers.is_a?(Hash))
      end

      it "has at least one value" do
        assert(unique_feed_identifiers.values.size > 0)
      end
    end


    describe "floorplans" do
      let(:floorplans) { parsed_property_hash[:floorplans] }
      let(:expected) { eval(File.read("#{FILE_DIR}/expected_floorplans.rb")) }

      it "is an array of a floorplans collection" do
        assert(floorplans.is_a?(Array))
      end

      # it "returns a correct information" do
      #   assert_equal(expected, floorplans)
      # end
    end


    describe "photo_urls" do
      let(:photo_urls) { parsed_property_hash[:photo_urls] }

      # TODO - investigate - currently returns [nil, nil, nil, ...]
      it "is an array of a photo_urls collection" do
        assert(photo_urls.is_a?(Array))
      end
    end

    describe "amenities" do
      let(:amenities) { parsed_property_hash[:amenities] }

      # TODO
      it "is an array of a amenities collection" do
        assert(amenities.is_a?(Array))
      end
    end



    # ---
    # Address-specific fields
    # ---


    describe "address" do
      let(:address) { parsed_property_hash[:address] }

      it "is a string of a street address" do
        assert(address.is_a?(String))
      end
    end

    describe "county" do
      let(:county) { parsed_property_hash[:county] }

      it "is a string of a county" do
        assert(county.is_a?(String))
      end
    end

    describe "zip" do
      let(:zip) { parsed_property_hash[:zip] }

      it "is a numeric string of a zipcode" do
        assert(zip.is_a?(String))
        assert(!!(zip =~ /\A[0-9]+\z/))
      end
    end

    describe "state" do
      let(:state) { parsed_property_hash[:state] }

      it "is a string of a state" do
        assert(state.is_a?(String))
      end
    end

    describe "country" do
      let(:country) { parsed_property_hash[:country] }

      it "is a string of a country" do
        assert(country.is_a?(String))
      end

      it "is coerced into United States by default" do
        assert_equal("United States", country)
      end
    end

    describe "latitude" do
      let(:latitude) { parsed_property_hash[:latitude] }

      it "is a string of a latitude" do
        assert(latitude.is_a?(Numeric))
      end
    end

    describe "longitude" do
      let(:longitude) { parsed_property_hash[:longitude] }

      it "is a string of a longitude" do
        assert(longitude.is_a?(Numeric))
      end
    end
  end


  # =======================================================
  # PropertyParser
  # =======================================================


  # MORE TESTS...

end

```