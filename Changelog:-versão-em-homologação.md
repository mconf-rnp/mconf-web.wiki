Changelog para a versão atualmente em homologação. Inclui apenas as diferenças entre a versão em produção e a versão em homologação, que é normalmente mais atual. Para o changelog completo ver [[versão em produção|Changelog:-versão-em-produção]].

Última revisão considerada: [5a725146c](https://github.com/mconf-rnp/mconf-web/commit/5a725146c0a33b2bc79a89e00ffab47659c9414f). Última atualização em 21/01/2015.


### Next update, not online yet

* [#1424] Resque processes were not being stopped properly.
* [#1276] Prevent upload of attachments with the same name to a space.
* [#1275] Create a recent activity when an attachment is uploaded.
* [#1420] When a user is not signed in and access a page he has no access to, the user is now redirected to the sign in page instead of receiving a permission error (403).
* [#1413] Make the "resend confirmation email" page work as it should when a user is signed in.
* [#1424] Fix wrong command to stop resque workers. Was leaving several "zombie" workers when the application was restarted.
* [#1082] Prevent crashes in production when an image is not found.
* [#1436] Remove the link between a space's visibility and its web conference room's visibility. Now public spaces can have private rooms and private spaces can have public rooms.
* [#1173] Better control over disabled resources. Prevent users from accessing things related to disabled spaces or disabled users.
* Fix download of all attachments in a zip file.

Notes:
* Requires an update in the config files of Monit for #1224


