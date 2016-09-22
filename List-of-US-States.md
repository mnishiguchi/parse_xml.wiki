- [https://github.com/jim/carmen](https://github.com/jim/carmen)

```rb
require 'carmen'
include Carmen

      def us_states
        # https://github.com/jim/carmen
        us_region_names = Country.coded('US').subregions.map(&:name)
        us_region_codes = Country.coded('US').subregions.map(&:code)
        us_states       = us_region_codes + us_region_names
      end
```