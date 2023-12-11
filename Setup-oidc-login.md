1. Open a free account on https://auth0.com/
    * Can use google login to signup
2. Go to Applications
    * Hit Create application
    * Choose Native type
2. Hit Settings of your new application
   * Enter allowed callback urls https://localhost:8407/oidc/callback
   * Enable Refresh Token Rotation
   * Go to advanced settings > Grant types and Enable Device code
   * Save changes
3. Scroll all the way up copy the Domain and use it as oidc issuer (important to have the https:// prefix and end with the /)
   * `lxc config set oidc.issuer=https://dev-abcdef.us.auth0.com/`
4. Copy the Client ID and use it as oidc client id
   * `lxc config set oidc.client.id=6f6f6f6f6f6f`
5. Hit APIs and copy the API Audience, use it as oidc audience
   * `lxc config set oidc.audience=https://dev-abcdef.us.auth0.com/api/v2/`

Now you can hit https://localhost:8407 with an unauthenticated browser and use SSO login. Use the crendentials for auth0