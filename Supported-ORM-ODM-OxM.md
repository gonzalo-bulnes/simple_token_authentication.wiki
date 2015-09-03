Support exists for [[ActiveRecord|https://github.com/rails/rails/tree/master/activerecord]] and [[Mongoid|https://github.com/mongodb/mongoid]]. Experimental support exists for [[Neo4j|https://github.com/neo4jrb/neo4j]].

ActiveRecord
------------

_Available since_: [[v1.0.0|https://github.com/gonzalo-bulnes/simple_token_authentication/releases/tag/v1.0.0]]

Any models which inherits from `ActiveModel::Base` can act as [[token authenticatable]]:

```ruby
class User < ActiveRecord::Base
  acts_as_token_authenticatable

  # Note: you can include any module you want. If available,
  # token authentication will be performed before any other
  # Devise authentication method.
  #
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable and :omniauthable
  devise :invitable, :database_authenticatable,
         :recoverable, :rememberable, :trackable, :validatable,
         :lockable

  # ...
end
```

If the model or models you chose have no :authentication_token attribute, add them one (with an index):

```bash
rails g migration add_authentication_token_to_users authentication_token:string:index
rake db:migrate
```

Mongoid
-------

_Available since_: [[v1.6.0|https://github.com/gonzalo-bulnes/simple_token_authentication/releases/tag/v1.6.0]]

Any kind of `Mongoid::Document` can act as [[token authenticatable]]:

```ruby
# app/models/user.rb

class User
  include Mongoid::Document
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable and :omniauthable
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :trackable, :validatable

  ## Token Authenticatable
  acts_as_token_authenticatable
  field :authentication_token

  # ...
end
```

Neo4j
-----

_Experimental_: see [[#98|https://github.com/gonzalo-bulnes/simple_token_authentication/issues/98]] for details

It allows any kind of `Neo4j::ActiveNode` to acts as [[token authenticatable]].
