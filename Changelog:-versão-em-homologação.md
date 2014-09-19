Changelog para a versão atualmente em homologação. Inclui apenas as diferenças entre a versão em produção e a versão em homologação, que é normalmente mais atual. Para o changelog completo ver [[versão em produção|Changelog:-versão-em-produção]].

Última revisão considerada: [1658ffe357](https://github.com/mconf-rnp/mconf-web/commit/1658ffe3578f9ecef33449646688f5b286f4ff8c)

19/09/2014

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
