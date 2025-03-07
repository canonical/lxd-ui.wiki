## Setup OIDC login with auth0.com

content moved to [official documentation](https://documentation.ubuntu.com/lxd/en/latest/howto/oidc_auth0/)

## Setup custom claim for permission group mapping

content moved to [official documentation](https://documentation.ubuntu.com/lxd/en/latest/howto/oidc_auth0/)

## Setup OIDC with local keycloak
1. Download keycloak as per the [getting started guide](https://www.keycloak.org/getting-started/getting-started-zip).
    1. Download [keycloak-25.0.4.zip](https://github.com/keycloak/keycloak/releases/download/25.0.4/keycloak-25.0.4.zip)
    2. Extract the file and run `bin/kc.sh start-dev` from within the folder
    3. Open http://localhost:8080/ and create an admin user with password.
    4. Login with the admin user to the console
2. Create a realm. Click "keycloak" dropdown in the top left corner of the admin console. Click "create realm". Enter a name (i.e. `foo-realm`) leave the rest blank.
3. Go to "Realm Settings" on the newly created realm and enter the IP or domain that lxd will use to reach keycloak as  "Frontend URL:" `http://10.237.187.1:8080`. Click save.
4. Go to "Clients", "Create clients". Enter a "Client ID" i.e. `foo-client` and click "Next"
5. Enable the "OAuth 2.0 Device Authorization Grant". Click "Next".
6. Enter a "Valid redirect URIs", this is your lxd ip or domain with a suffix /oidc/callback i.e. `https://10.192.38.215:8443/oidc/callback`. Hit "Save".
7. Go to "Users" and "Create new user", enter a "Username", leave the rest blank.
8. On the user detail page hit "Credentials" and "Set password". Save the new password. We are done in Keycloak
9. Configure LXD with the two commands `lxc config set oidc.issuer=http://10.237.187.1:8080/realms/foo-realm` and `lxc config set oidc.client.id=foo-client`.
10. Now you can login to the UI with the user created in step 7.

## Setup OIDC with Ory Hydra
1. Create an Ory Hydra account
2. Go to the Ory Console. Create a client by going to `OAuth 2` -> `OAuth2 Clients`. Click `Create OAuth2 Client` then select the `Mobile / SPA` option. Enter a client name e.g. `lxd-ory-client`. In the `Scope` field, make sure to add `email` and `profile` scopes. Enter the callback redirect URIs for the client e.g. `https://localhost:8414/oidc/callback`. Leave everything else in the create client form as is.
3. In LXD, set `oidc.issuer` and `oidc.audience` to the issuer URL value from the Oauth 2 Overview tab e.g. `lxc config set oidc.issuer=https://<ory-host>.com`.
4. Set `oidc.client.id` as the id for the client created in step 2. You can find the id in the client details page.
5. Now go to the LXD login page, click on "Login with SSO" and you will be redirected to the Ory login page. Create an user by signing up and follow the instructions.