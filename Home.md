## Basic usage

```ruby
Callapi::Routes.draw do
  get :notes
  post :notes
end

response = get_notes_call.response
response.data    #=> [{"id"=>1, "title"=>"Jogging in park"}, {"id"=>2, "title"=>"Pick-up posters from post-office"}]

response.body    #=> '[{"id":1,"title":"Jogging in park"},{"id":2,"title":"Pick-up posters from post-office"}]'

post_notes_call(id: 1, title: "Swimming")  # Request with params

post_notes_call(id: 1, title: "Swimming").
  add_headers('X-SECRET-TOKEN' => '783hdkfds349') # Request with params and headers
```