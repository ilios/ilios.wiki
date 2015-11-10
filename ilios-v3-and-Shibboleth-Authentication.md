Ilios makes a few assumptions regarding the Shibboleth implementation that need to be met in order for it to work _right_. 

1. The IdP _must_ assert `eppn` as a user attribute in authenticated user sessions. No other user attributes are processed by Ilios.
2. Logging out of Ilios will land the user at the `/Shibboleth.sso/Logout` path  on the SP. Customize the applicable logout page template in your Shibboleth implementation, e.g. to point back at your Ilios instance or to match our organizations look and feel.