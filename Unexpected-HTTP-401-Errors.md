## Most common causes

### Misplaced Devise callbacks

  [doc]: https://github.com/gonzalo-bulnes/simple_token_authentication#integration-with-other-authentication-and-authorization-methods

_Simple Token Authentication_ ensures integration with other Devise authentication strategies through its [**fallback** option][doc]. That option takes care of ensuring that Devise authorization mechanisms do not prevent token authentication to be performed.

Unexpected HTTP 401 errors may happen (`{"error":"You need to sign in or sign up before continuing."}`), when an `authenticate_user!` callback is placed **before** the _token authentication handler_ declaration:
- in the [same controller](https://github.com/gonzalo-bulnes/simple_token_authentication/wiki/Unexpected-HTTP-401-Errors#in-the-same-controller)
- in a [parent controller](https://github.com/gonzalo-bulnes/simple_token_authentication/wiki/Unexpected-HTTP-401-Errors#in-a-parent-controller) (e.g. `ApplicationController`)

#### In the same controller

##### Wrong

```ruby
# app/controllers/some_controller.rb

class SomeController < ApplicationController

  before_action: :authenticate_admin! # will prevent token authentication if it fails
  acts_as_token_authentication_handler_for Admin

  # ...
end
```

##### Solution

```ruby
# app/controllers/some_controller.rb

class SomeController < ApplicationController

  acts_as_token_authentication_handler_for Admin

  # Because it defaults to `fallback: :devise`,
  # the token auth. declaration is equivalent to:
  #acts_as_token_authentication_handler_for Admin
  #before_action: :authenticate_admin!

  # ...
end
```

#### In a parent controller

##### Wrong

```ruby
# app/controllers/parent_controller.rb

class SomeController < ParentController

  before_action: :authenticate_admin! # will prevent token authentication if it fails

  # I assume that we don't want to remove this callback because
  # it is used by other controllers as well.

  # ...
end
```

```ruby
# app/controllers/some_controller.rb

class SomeController < ParentController

  acts_as_token_authentication_handler_for Admin

  # ...
end
```

##### Solution

```ruby
# app/controllers/some_controller.rb

class SomeController < ApplicationController

  # Order matters when defining or skipping callbacks,
  # the Devise callback must be skipped BEFORE declaring token auth. handling
  skip_before_action: :authenticate_admin!
  acts_as_token_authentication_handler_for Admin

  # Because it defaults to `fallback: :devise`,
  # the token auth. declaration is equivalent to:
  #acts_as_token_authentication_handler_for Admin
  #before_action: :authenticate_admin!

  # ...
end
```

