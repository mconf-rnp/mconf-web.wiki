Changelog para a versão atualmente em homologação. Inclui apenas as diferenças entre a versão em produção e a versão em homologação, que é normalmente mais atual. Para o changelog completo ver [[versão em produção|Changelog:-versão-em-produção]].

Última revisão considerada: [7b414f6b21](https://github.com/mconf-rnp/mconf-web/commit/7b414f6b210fb43d0d2ff4c5012ff32f3ea0ed22)

### 13/10/2014

* [#1062] Show temporary page for users not yet approved. Works for users registered locally or created via Shibboleth or LDAP.
* [#1186, #1356] Send and email to global or institutional admins when a user registers. Also notify the users when an administrator approves their account.
* [#1309] Devise's mails and error messages now using the correct locale (priority: user's locale, site's locale, default locale).
* [#1374] Fix unresponsive js in the form to invite people to conferences.
* [#1376] Fix permissions for users in web conference rooms of spaces. All members were joining as moderators when some should join as attendees.
* [#1365] Fix handling error when sending emails.
* Update Apache configuration files for Apache 2.4, default in Ubuntu 14.04.
* Update BigbluebuttonRails, now using `resque-scheduler` instead of whenever/cron.
* Fix images not being shown in production (use of the helper `image-url` in css and js files).

### 19/09/2014

* [#1312] Prevent users that had their account disabled from signing in via shibboleth.
* [#1322] Better registration confirmation email: when an admin needs to confirm the account, send the email to the user saying that the account was created but needs approval; when admins don't need to approve accounts, send the default confirmation email, with the confirmation link.
* [#722] API calls to `create` and `join` now use the parameter `createTime`, that prevents the join URLs from being captured and reused in future meetings.
* [#1203] Better error pages (403, 404): show more information in some cases to try to help the user find what he was trying to find; cleaner and less "scary-red" pages.
* [#1354] Fix confirmation dialogs after the migration to Rails 4.
* Fixes on private messages after the migration to Rails 4.
* Prevent admins from making themselves normal users.
* Several small improvements in the webconf invitation email: better layout for the email, better time zones and internationalization, reviewed the strings.
* Several new integration tests for the sign in via shibboleth.
* Other smaller bug fixes.
