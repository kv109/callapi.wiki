## Basic usage

```ruby

Callapi::Config.configure { |config|  config.api_host = 'http://your.api.org/v2' }

Callapi::Routes.draw do
  get :notes
  post :notes
end

get_notes_call.response.data.each do |note|
  p note['title']
end

get_notes_call.response.body    #=> '[{"id":1,"title":"Jogging in park"},{"id":2,"title":"Pick-up posters from post-office"}]'

post_notes_call(id: 1, title: "Swimming")  # Request with params

post_notes_call(id: 1, title: "Swimming").
  add_headers('X-SECRET-TOKEN' => '783hdkfds349') # Request with params and headers
```