# Reusing certificates

You have previously created a client certificate and imported it to your browser. The certificate is selected for the current site. In that case, you can generate a token on the LXD command line and paste it into your browsers lxd-ui to gain access. You can now use the same client certificate for multiple LXD sites.

This is described in LXD-UI by the "A client certificate must be present and selected in your browser" notification.

# Proxy Server and client certificates

An HTTP proxy in front of LXD-UI will not forward the client certificate. You need to either use a TCP based proxy, or rely on OIDC as an authentication method.

# Firefox not authenticated

Firefox remembers a decision to not use a certificate on a domain or IP/port. Validate in "settings > privacy > view certificates > authentication decisions" if your host is listed as "send no cert". If so, delete that entry. You might have to restart the browser afterwards for the change to take effect. Next time you open LXD-UI, the browser should ask which certificate to use. But only if a certificate was previously imported to Firefox.

![image](https://github.com/user-attachments/assets/df7b789d-adef-43d2-8601-24502e38a511)