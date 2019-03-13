
|   HTTP verb   |      URL      | Doorkeeper Controller   | Parameters |
| ------------- | ------------- | ------------- | ---------- |
| GET | /.well-known/openid-configuration | OpenidConnect::DiscoveryController#provider | |
| GET | /oauth/authorize | AuthorizationsController#new | client_id, nonce, redirect_uri, response_type, scope, state |
| GET | /.well-known/openid-configuration | OpenidConnect::DiscoveryController#provider | |
| POST | /oauth/token | TokensController#create | grant_type, code, redirect_uri, scope |
| GET | /oauth/discovery/keys | OpenidConnect::DiscoveryController#keys | |
| GET | /oauth/userinfo | OpenidConnect::UserinfoController#show  | |