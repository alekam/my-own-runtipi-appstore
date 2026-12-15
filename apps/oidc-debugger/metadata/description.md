

# OpenID Connect provider debugger

Multi-platform Docker image to test and troubleshoot OpenID Connect (OIDC) Providers (OP). This containers provides a minimalist Relying Party (RP) with verbose logs enabled including all HTTP requests and responses. Used in conjunction with the network logs of your web browser, it provides a full picture of the OP's behavior to help understand and troubleshoot the OIDC flow.


[GitHub](https://github.com/leplusorg/openid-connect-provider-debugger)


## Parameters

Settings are passed to the Docker image using environment variables (e.g. using the -e command-line option) or directly to NGINX using URL parameters.

### oidc_client_id

Description: the OpenID Connect Client ID.

Mandatory: yes

Default: none

### oidc_client_secret

Description: the OpenID Connect Client Secret (WARNING: this sensitive value will appear in the logs of the Docker so please do not share your logs without redacting this value).

Mandatory: yes

Default: none

### oidc_discovery

Description: the URI of the OpenID Connect Provider discovery endpoint (usually a URI ending in something like "/.well-known/openid-configuration").

Mandatory: yes

Default: none

### oidc_redirect_uri

Description: the OpenID Connect redirect URI (typically if you are running the instance locally on port 8080, it would be [http://localhost:8080/login](http://localhost:8080/login)).

Mandatory: yes

Default: none

### oidc_scope

Description: the OpenID Connect scope (e.g. "openid email profile").

Mandatory: no

Default: "openid email profile" (coming from the [https://github.com/zmartzone/lua-resty-openidc](https://github.com/zmartzone/lua-resty-openidc) dependency).

### oidc_post_logout_uri

Description: the OpenID Connect post_logout_redirect_uri (if you running the instance locally on port 8080, it could be [http://localhost:8080/status](http://localhost:8080/status)). You might have to configure this URI in the OP's admin console.

Mandatory: no

Default: none.

### page_content_type

Description: the content type of the resulting JSON (e.g. `application/json`). E.g. for cypress tests you might want to set this to `text/html`. Note: this does not change the content of the result only the content-type header.

Mandatory: no

Default: `application/json`

## Endpoints

The following endpoints are available: `/debug`, `/login`, `/logout`, `/status`

`/debug` is used to initiate and end the OpenID Connect flow. If the user is authenticated, it will display the JSON document containing the tokens and user information.

`/login` is the redirect URI where the OP will send the user after authentication. It will build up the session state and redirect the user back to the /debug endpoint.

`/logout` is used to end the session and log the user out of the OP. If a post_logout_redirect_uri (oidc_post_logout_uri argument) is provided, the user will be redirected to that URL from the OP.

`/status` is a simple page that displays the current session state as a JSON document. There are three possible states: "not_authenticated", "authenticated" and "session_active_but_no_user". This might be a good place for a post_logout_redirect_uri.

Note: `/debug`, `/login` and `/logout` share all the same code. `/debug` and `/login` behave absolutely identical, while `/logout` behaves differently because of the used OIDC lua library.


