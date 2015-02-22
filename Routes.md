##### Available HTTP methods
```ruby
Callapi::Routes.draw do
  get :results     #=> #get_results_call
  post :results    #=> #post_results_call
  put :results     #=> #put_results_call
  patch :results   #=> #patch_results_call
  delete :results  #=> #delete_results_call
end
```

<br>
##### Params
```ruby
Callapi::Routes.draw do
  get 'users/:id'                 #=> #get_users_by_id_call(id: 109) | :id is required
  put 'users/:id'                 #=> #put_users_by_id_call(id: 109, name: 'Kacper', age: 467)
  put 'users/:id/posts/:post_id'  #=> #put_users_by_id_posts_by_post_id_call(id: 109, post_id: 209)
end
```

Calling API without required params will raise exception:
```ruby
put_users_by_id_posts_by_post_id_call.data   #=> Callapi::MissingParamError: could not found: :id, :post_id for "/users/:id/posts/:post_id"
```
<br>
##### Namespaces
```ruby
Callapi::Routes.draw do
  get 'users'               #=> #get_users_call
  
  namespace 'users' do
    get ':id'               #=> #get_users_by_id_call(id: 109)
    delete ':id'            #=> #delete_users_by_id_call(id: 109)
  end
  
  namespace 'users/:id/posts' do
    get ':post_id'          #=> #get_users_by_id_posts_by_post_id_call(id: 109, post_id: 209)
  end
end
```

<br>
##### Options
```ruby
Callapi::Routes.draw do
  get 'users', parser: Callapi::Call::Parser::Json
end
```

(See more about [parsers](https://github.com/kv109/Callapi/wiki/Parsers))