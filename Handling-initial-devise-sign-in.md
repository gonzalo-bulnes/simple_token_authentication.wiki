## The problem
[simple_token_authentication](https://github.com/gonzalo-bulnes/simple_token_authentication) only provides the functionality to authenticate a user based on their `authentication_token`. 

The issue that remains is to handle the **first contact** from the API and return the `authentication_token`. 

## The solution

The following is one possible approach: 

```ruby
class Users::SessionsController < Devise::SessionsController

  def create
    respond_to do |format|
       format.any(*navigational_formats) { super }
       format.json {return_authentication_token}
    end
  end

  protected

  def return_authentication_token
    self.resource = warden.authenticate!(auth_options)
    sign_in(resource_name, resource)
    render json: {
      success: true,
      auth_token: resource.authentication_token,
      email: resource.email
    }
  end

end
```