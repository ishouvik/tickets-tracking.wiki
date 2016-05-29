API is built using `REST` principles which ensures predictable URLs that make writing applications easy. This API follows HTTP rules, so a wide range of HTTP clients can be used to interact with the API.

## App Authorization
We use `Oauth2` protocol to authorise remote applications to connect the Rails app via API with Rails [Doorkeeper](https://github.com/doorkeeper-gem/doorkeeper) gem

## Registering a new app
- Login on the web interface of the Rails app
- Navigate to **Admin home > Applications > New Application**
- Fill up the form with proper information and create the Application
- You would redirected to the Application `show` page which should have **Application Id** and **Secrect** credentials.
- Use these information to authorize your app.

### Oauth2 auth
- **Auth URL**: `oauth/authorize`
- **Access Token URL**: `oauth/token`

| Params | Location | Description | 
|--------|:--------:|:------------|
| Authorization | Header | Oauth2 access token |


By default this authorization token does not expire to let the registered apps connect to the API source seamlessly. You can change this behaviour on `config/initializers/doorkeeper.rb` 

## User Authentication
We use [Devise Token Auth](https://github.com/lynndylanhurley/devise_token_auth) gem to validate token based authentication for user accounts. The 

| Params | Location | Description | 
|--------|:--------:|:------------|
| uid | Header | User email |
| access-token | Header | Unique auth token generated with every single request made via API 
| client | Header | Remote app client |
| expiry | Header | Token expiration timestamp |


## API Namespace and Versioning
- APIs for all resources are available under the `/api/:version/` namespace.
- For example the `GET` method for `tickets/categories` for API **version 1** would be accessible from `api/v1/tickets/categories`