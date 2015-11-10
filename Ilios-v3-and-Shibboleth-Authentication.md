Ilios makes a few assumptions regarding the Shibboleth implementation that need to be met in order for it to work right. 

1. The IdP _must_ assert `eppn` as an attribute in authenticated user sessions. No other user attributes are processed by Ilios.
2. Logging out of Ilios will land the user at the `/Shibboleth.sso/Logout` path  on the SP. Customize the applicable page template in your Shibboleth implementation, e.g. to point back at your Ilios instance or to match your organization's look and feel. 


### Resources
- [Shibboleth Guide to Logout](https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPLogoutInitiator)