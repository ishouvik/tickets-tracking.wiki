API is built using `REST` principles which ensures predictable URLs that make writing applications easy. This API follows HTTP rules, so a wide range of HTTP clients can be used to interact with the API.


## App Authorization
We use `Oauth2` protocol to authorise remote applications to connect the Rails app via API with Rails [Doorkeeper](https://github.com/doorkeeper-gem/doorkeeper) gem

| Parameter | Location | Description | 
|-----------|:--------:|:------------|
| Authorization | Header | Oauth2 access token |


By default this authorization token does not expire to let the registered apps connect to the API source seamlessly. You can change this behaviour on `config/initializers/doorkeeper.rb` 

## User Authentication
We use [Devise Token Auth](https://github.com/lynndylanhurley/devise_token_auth) gem to validate token based authentication for user accounts. The 

| Parameter | Location | Description | 
|-----------|:--------:|:------------|
| uid | Header | User email |
| access-token | Header | Unique auth token generated with every single request made via API 
| client | Header | Remote app client |
| expiry | Header | Token expiration timestamp |