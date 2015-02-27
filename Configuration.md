### Configuration: options and usage

Available options are:

- `api_host`
- `default_response_parser`
- `log_level`

```ruby
Callapi::Config.configure do |config|
  config.api_host = 'http://your.api.org/v2'

  # see Parsers section
  config.default_response_parser = Callapi::Call::Parser::Json::AsObject
  
  # :none is only possible option. turns off logs.
  config.log_level = :none
end
```