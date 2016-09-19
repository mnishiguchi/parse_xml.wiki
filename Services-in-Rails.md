
- Flog gem: Measure the pain in code
- [Rails Conf 2013 Simple and Elegant Rails Code with Functional Style](https://youtu.be/glU_I3Xiooc)

- User PORO services
- Stateless
- No private methods
- Organizer object to wrap multiple actions

```rb
# services/some_action.rb
module Services
  class SomeAction
    def self.call
      #...
```


