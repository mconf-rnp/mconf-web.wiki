Changelog para a versão atualmente em homologação. Inclui apenas as diferenças entre a versão em produção e a versão em homologação, que é normalmente mais atual. Para o changelog completo ver [[versão em produção|Changelog:-versão-em-produção]].

Última revisão considerada: [d3a60de1f5ea](https://github.com/mconf-rnp/mconf-web/commit/d3a60de1f5ea05b79b1061012ac435077f7c7822). Última atualização em 03/06/2015.

### _In development_

* [#1651] New rake task to set a new dial number for all web conference rooms.

Notes:

* Set a dial number pattern in the website and run `rake mconf:generate_dial_numbers` to set dial numbers on all rooms.

### 03/06/2015

* [#1504] Add options to filter institution admins and the users' institution in the user management page.
* Strip domain from usernames that are emails for new LDAP users. When a user is being created after a sign in via LDAP, it will now auto remove the "@domain" part of the email in case the attribute in the username field is an email.
* Add option to set the redis database that should be used, so now we can connect to an external redis server.


### 26/05/2015

* [#1588] Fix users not being automatically confirmed when created in an institution that is full.
* [#1599] Institution admins are now not be able to create users if the institution is full and the recording flag is automatically set to false if there are still free slots to create users but there are no recording slots left.
* [#1618] Fix downloaded attachments being always empty.
* [#1616] Add "invitation-url" metadata to all meetings created. This attribute will be used by the mobile client to store a local list of "past meetings".
* Modify resque's initialization process to allow the application to connect to an external redis server.
* Update resque scripts to also work with a system-wide rbenv.

Note:

* Can update ruby to be installed system-wide.


### 15/05/2015

* [#1415] Add js responses to common errors (404, 500, 403). Helps to prevent "UnknownFormat" errors.
* [#1398] Fix `(ActionController::UnknownFormat) "ActionController::UnknownFormat"`.
* [#1502] Fix error when an admin tried to accept his own request to join a space.
* [#1512] Disable spaces when the last admin is removed (was already doing it when the user was disable, but not when the user was removed).
* [#1503] Improved the search for users in the management page: allow multiple words in the text field and added the filters role (admin, user), account status (enabled, disabled), approval status (approved, not approved yet), "can record" flag.
* [#1547] Form to invite people to a conference wasn't focusing the right component, which generated confusion and possible errors when submitting the form.
* [#1554] The form to send feedback is not only be available to logged users.
* [#1546] Fix background error when a recent activity for a join request ad an invalid owner.
* [#1551] Fix invalid filters in `/manage/users` when the query is an email (e.g. `/manage/users?q=user%40mail.com` would open the correct page but the query input text would be `user%40mail.com` instead of the correct `user@mail.com`).