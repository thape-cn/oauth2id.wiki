
|   HTTP verb   |      URL      |  Controller   | Parameters |
| ------------- | ------------- | ------------- | ---------- |
| GET | /.well-known/openid-configuration | Doorkeeper::OpenidConnect::DiscoveryController#provider | |
| GET | /oauth/authorize | Doorkeeper::AuthorizationsController#new | client_id, nonce, redirect_uri, response_type, scope, state |
| GET | /.well-known/openid-configuration | Doorkeeper::OpenidConnect::DiscoveryController#provider | |
| POST | /oauth/token | Doorkeeper::TokensController#create | grant_type, code, redirect_uri, scope |
| GET | /oauth/discovery/keys | Doorkeeper::OpenidConnect::DiscoveryController#keys | |
| GET | /oauth/userinfo | Doorkeeper::OpenidConnect::UserinfoController#show  | |