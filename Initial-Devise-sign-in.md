_Simple Token Authentication_ only provides the functionality to authenticate a user based on their `authentication_token`.

When used to authenticate API clients (e.g. a front-end or mobile app), the client is responsible for retrieving the _authentication token_ in the first place. Typically that is done using another Devise strategy for sign in (e.g. _database authentication_ where users provide their email and password).

This _How-to_ explains how to modify Devise JSON response to a successful sign in so that it includes the current user _authentication token_.

Note that once that the _authentication token_ is stored in the API client, users don't need to provide their password again until the token is renewed (server-side).

## Server-side

The following example (based on [`Devise::SessionsController` v4.1][src]) is one possible approach to return the current user's authentication token after a successful sign in: 

```ruby
# app/controllers/users/sessions_controller.rb

class Users::SessionsController < Devise::SessionsController

  def create
    respond_to do |format|
       format.any(*navigational_formats) { super }
       format.json do
         self.resource = warden.authenticate!(auth_options)
         sign_in(resource_name, resource)
         respond_with_authentication_token(resource)
       end
    end
  end

  protected

  def respond_with_authentication_token(resource)
    render json: {
      success: true,
      auth_token: resource.authentication_token,
      email: resource.email
    }
  end

end
```

Thanks [@jeremylynch][orig]!

  [src]: https://github.com/plataformatec/devise/blob/4-1-stable/app/controllers/devise/sessions_controller.rb#L15-L22
  [orig]: https://github.com/gonzalo-bulnes/simple_token_authentication/issues/293


### Changing the routes to match the new updated Sessions Controller 
```ruby
# routes.rb file:

 devise_for :users, only: [:sessions], controllers: {sessions: 'users/sessions'}

```

### Using full Rails

#### InvalidAuthenticityToken error

You can solve the error `ActionController::InvalidAuthenticityToken in Users::SessionsController#create` by adding
 the following to your `Applicationcontroller`:


```ruby
  # app/controllers/application_controller.rb

  protect_from_forgery with: :null_session, if: :json_request?

  protected

  def json_request?
    request.format.json?
  end

```

#### Testing request with cURL

```
curl --request POST \
  --url http://localhost:3000/users/sign_in \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --data '{
	"user": {
		"email":"user@user.com",
		"password":"password"
	}
}'
```

## Client-side

_Have you implemented *token authentication* in a mobile app or a front-end component? Contributed examples would be welcome!_