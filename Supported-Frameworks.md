

Support exists for [[Rails|https://github.com/rails/rails]] applications and [[Rails API|https://github.com/rails-api/rails-api]] applications. Experimental support exists for [[Grape|https://github.com/ruby-grape/grape]] applications.

Rails
-----

_Available since_: [[v1.0.0|https://github.com/gonzalo-bulnes/simple_token_authentication/releases/tag/v1.0.0]]

Any controller which inherits from `ActionController::Base` can act as a [[token authentication handler]]:

```ruby
SomeController < ActionController::Base
  acts_as_token_authentication_handler_for User
end
```

Rails::API
----------

_Available since_: [[v1.7.0|https://github.com/gonzalo-bulnes/simple_token_authentication/releases/tag/v1.7.0]]

Any controller which inherits from `ActionController::API` can act as a [[token authentication handler]]:

```ruby
SomeController < ActionController::API
  acts_as_token_authentication_handler_for User
end
```

Grape
-----

_Experimental_: see [[#138|https://github.com/gonzalo-bulnes/simple_token_authentication/issues/138]] for details

 It allows any controller which inherits from `Grape::API` to act as a [[token authentication handler]]:

```ruby
SomeController < Grape::API
  acts_as_token_authentication_handler_for User
end
```

