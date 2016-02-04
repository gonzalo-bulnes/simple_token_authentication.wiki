

Support exists for [[Rails|https://github.com/rails/rails]] applications, [[Rails API|https://github.com/rails-api/rails-api]] and [[Rails Metal|http://weblog.rubyonrails.org/2008/12/17/introducing-rails-metal]] applications. Experimental support exists for [[Grape|https://github.com/ruby-grape/grape]] applications.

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

Rails Metal
-----------

_Available since_: [[v1.12.0|https://github.com/gonzalo-bulnes/simple_token_authentication/releases/tag/v1.12.0]]

Any controller which inherits from `ActionController::Metal` can act as a [[token authentication handler]]:

```ruby
SomeController < ActionController::Metal
  acts_as_token_authentication_handler_for User
end
```

See it in action in this [example application][metal-example]!

  [metal-example]: https://github.com/singfoom/metal_simple_token_authentication_example

Grape
-----

_Experimental_: see [[#138|https://github.com/gonzalo-bulnes/simple_token_authentication/issues/138]] for details

 It allows any controller which inherits from `Grape::API` to act as a [[token authentication handler]]:

```ruby
SomeController < Grape::API
  acts_as_token_authentication_handler_for User
end
```

