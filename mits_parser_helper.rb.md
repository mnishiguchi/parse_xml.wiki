```
#
# We define utility methods that are to be used in MitsParser and its supporting
# procedures.
#


# Enhance the Hash class with a few Hashie modules.
class Hash
  include Hashie::Extensions::DeepFind
  include Hashie::Extensions::DeepLocate
end
class Array
  include Hashie::Extensions::DeepFind
  include Hashie::Extensions::DeepLocate
end


module MitsParserHelper

  # Retrieves the value object of the specified path. If the specified path
  # contains an array, it travarses and search on all the elements.
  # - param data - a hash, array or string
  # - param path - an array of ["path", "to", "node"]
  # - return value if any datatype
  # ---
  # NOTE: This method does something similar to what Hash#dig does but
  # the difference is this method proceed recursively even if the path contains
  # arrays.
  def dig(data, path)
    raise ArgumentError.new("path must be an array") unless path.is_a?(Array)

    return data if path.empty?  # Base case

    # Pop a node from the path list.
    current_node, remaining_path = path[0], path[1..-1]

    # Continue the process according to the current condition.
    if current_node == "Array"
      # Recurse on all the nodes in the array.
      data.map { |h| MitsParser.dig(h, remaining_path) }
    elsif data.is_a?(Hash) && (new_data = data[current_node])
      # Recurse on the remaining path.
      MitsParser.dig(new_data, remaining_path)
    else
      []
    end
  end


  # Retrieves the value object of the specified paths. If the result is empty
  # it returns the specified default value.
  # - param data - hash, array or string
  # - param default_value - hash, array or string
  # - param paths - unlimited arrays of strings ["", ""], ["", ""]
  # - return a value at the specified path, or default value
  def dig_or_default(data, default_value, *paths)
    paths.each do |paths|
      result = MitsParser.dig(data, paths)
      result = result.compact.flatten if result.is_a?(Array)
      next if result.blank?
      return result
    end
    default_value
  end


  # Retrieves the value object of the specified paths. If the specified path
  # contains an array, it travarses and search on all the elements.
  # - param data - hash, array or string
  # - param paths - unlimited arrays of strings ["", ""], ["", ""]
  # - return a hash of path => value
  def dig_all(hash, *paths)
    raise ArgumentError.new("paths must be an array") unless paths.is_a?(Array)

    {}.tap do |results|
      paths.each do |paths|
        result = MitsParser.dig(hash, paths)
        result = result.compact.flatten if result.is_a?(Array)
        next if result.blank?
        results[paths.join.underscore.to_sym] = result
      end
    end
  end


  # Try freaking everything...ensures we pick up some weird keys in Floorplan
  def brute_force_keys(key)
    [key.singularize, key.pluralize].map do |r|
      [r.titleize, r.camelize, r.underscore, r.tableize, r.humanize]
    end.flatten.uniq
  end


  def safe_integer(value, cutoff = 0)
    return if value.nil?
    value = value.to_i if value.is_a?(String)
    (value <= cutoff) ? nil : value
  end

  # Returns array of values.
  def deep_find_all_by_key(data, key)
    data.deep_find_all(key)
  end


  # Returns array of key-value pairs(hashes).
  def deep_locate_by_key(data, key)
    data.deep_locate -> (k, v, object) { k == key && v.present? }
  end


  # FIXME - Currently not working
  def transform_hash(hash, transform_keys, transform_values)
    new_hash = {}.tap do |new_hash|
      hash.each do |key, value|
        if transform_keys.present?
          transformed_key   = transform_keys.key?(key) ? transform_keys[key] : key
          transformed_key   = transformed_key.underscore.to_sym if transformed_key
        end

        if transform_values.present?
          transformed_value =  transform_values.key?(value) ? transform_values[value] : value
        end

        next if [transformed_key, transformed_value].any?(&:nil?)
        next if transformed_value.is_a?(Hash) && transformed_value.blank?
        next if transformed_value.is_a?(Array) && transformed_value.blank?

        new_hash[transformed_key] = transformed_value
      end
    end
    new_hash.select { |k,v| v }.keys
  end
end

```