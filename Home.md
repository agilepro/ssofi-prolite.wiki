Welcome to the ssofi-prolite wiki!

* SSOFI stands for Single Sign-On Federated dentity
* SSOFI started out life as an OpenID provider.  Time has passed for OpenID, and it is no longer being supported by any of the big site, or any of the small sites, and compatibility with the OpenID protocol is no longer a goal.
* SSOFI provides a safe secure login site with capability for people to sign up and to reset their passwords.  
* On SSOFI, your ID is any email address that is active.
* Applications can use SLAP (SSOFI Lightweight Authentication Protocol) to securely check your identity.  SLAP is a pure REST/JSON protocol that implements the cerberos three-party exchange to authenticate without ever exposing your password to a third party.
* SSOFI runs in any TomCat and keeps all the data in a few data files.  It sends email to any standard SMTP server.  It does not need a database or any other complicated infrastructure.
* SSOFI is distributed as an easy-to-install WAR file.  There are a couple of parameters to configure, and it will guide you through the configuration if anything is wrong.

# Download: 

* The latest release is  [ssofiProvider_2016_02_23.war](http://kswenson.workcast.org/ssofi/ssofiProvider_2016_02_23.war)

