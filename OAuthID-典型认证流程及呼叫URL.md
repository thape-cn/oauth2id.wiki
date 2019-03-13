
|  URL (GET)     | Doorkeeper Controller   | Parameters |
| ------------- | ------------- | ---------- |
| /.well-known/openid-configuration | OpenidConnect::DiscoveryController#provider | |
| /oauth/authorize | AuthorizationsController#new | client_id, nonce, redirect_uri, response_type, scope, state |
| /.well-known/openid-configuration | OpenidConnect::DiscoveryController#provider | |
| /oauth/token (POST) | TokensController#create | grant_type, code, redirect_uri, scope |
| /oauth/discovery/keys | OpenidConnect::DiscoveryController#keys | |
| /oauth/userinfo | OpenidConnect::UserinfoController#show  | |