# Reusing certificates

You can use the same client certificate for multiple LXD sites. If you have previously created and imported a client certificate into your browser and selected it for the current LXD site, generate a token using the LXD command line and paste it into LXD-UI to gain access.

This is described in LXD-UI by the "A client certificate must be present and selected in your browser" notification.

# Proxy Server and client certificates

An HTTP proxy in front of LXD-UI will not forward the client certificate. You need to either use a TCP based proxy, or rely on OIDC as an authentication method.

# Firefox not authenticated

Firefox remembers a decision to not use a certificate on a domain or IP/port. Validate in "settings > privacy > view certificates > authentication decisions" if your host is listed as "send no cert". If so, delete that entry. You might have to restart the browser afterwards for the change to take effect. Next time you open LXD-UI, the browser should ask which certificate to use. But only if a certificate was previously imported to Firefox.

![image](https://github.com/user-attachments/assets/df7b789d-adef-43d2-8601-24502e38a511)

# macOS issues

If macOS is giving you a popup to enter the keychain password on every request, this might be due to settings on the client certificate. To fix the settings, follow the below steps:

1. Open the keychain app
2. search for your cert (likely lxd-ui)
3. Double-click the private key for your cert
4. Click "Access Control"
5. a. on macOS prior to 12.5.2 Hit the "+" in "Always allow access by these applications" and select Safari
5. b. on newer macOS, select "allow access from all apps"
6. Close dialogue
7. Close Keychain App
8. Restart Safari

