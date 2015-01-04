Changelog para a versão atualmente em homologação. Inclui apenas as diferenças entre a versão em produção e a versão em homologação, que é normalmente mais atual. Para o changelog completo ver [[versão em produção|Changelog:-versão-em-produção]].

Última revisão considerada: [1d3cbaadc](https://github.com/mconf-rnp/mconf-web/commit/1d3cbaadc1962081d8d9a4cac3d71c29aafa228c)

### 02/11/2014

* [#1234] Make the email a read only field since it can't be edited.
* [#1310] Fix bug: when a superuser tries to access a join request he received, he's redirected to the space. Includes several other internal improvements for join requests.
* [#1395] Fix recent activity when a user joins a space.
* [#1402] Send email to introducer when invite is rejected.
* [#1403] Fix bug: wait for approval mail not being sent in a few cases.
* [#1168] Use resque-scheduler instead of whenever/cron. The tasks moved were the tasks that update recordings and update meetings that ended.
* [#1400] Use hashes instead of ids to identify join request URLs.
* [#1105] Fix bug: "Private errors#error_404 (ActionView::MissingTemplate) "Missing template errors/error_500 with {:locale=>[..."
* [#1105, #1396] Fix bug: "Private errors#error_404 (ActionView::MissingTemplate) "Missing template errors/error_500 with {:locale=>[...".
* [#1391] Added timestamps to the log when in production.
* [#1370] Send a notification email when a user registers via Shibboleth and LDAP.
* [#1410] Allow global admins to set a user's password without having to enter the current password. Global admins will also be able to change their own password without entering the current password.
* [#1409] Fix bug: error when a user successfully signs in via local authentication but the LDAP server is down.
* [#1399] Fix bug: "(NoMethodError) "undefined method `fetch_is_running?' for nil:NilClass"".
* [#1372] Fix bug: error when a disabled user tries to sign in via LDAP.
* Disable SSL fallback on apache, protection against POODLE.

### 25/10/2014

* [#721] Use the parameter `userID` in `join` API calls: with this we can track the users from Mconf-Web that are in a conference and properly list them; improved the list of attendees in a space's web conference room.
* [#1142] Improved the name of the playbacks for recordings. Now there should be three links: "Playback" (the HTML5 player), "Download" (to download the video file), and "Download HTML" (to download the recording as HTML file). Playbacks can be set as visible or invisible, and one of them can be made the default: it will appear at the top of the lists always.
* [#1147] Fixed the displayed duration for recordings.
* [#1364] Made the title mandatory in the webconf invitation form. Includes as few improvements in the form as showing the required (`*`) tag next to all required fields.
* Organized abilities in multiple files. No impact for users, just an internal improvement.
* Removed possibility of using non specified locales.
* Fix noty's close.png not being found in production
* Fix ExceptionNotification after migration to 4.0.x (for Rails 4), now it can be used again.
* Fix the rake task `bigbluebutton_rails:meetings:finish`.
* Prevent XSS attack from javascript in several places (user search, space search, etc).
* Fix invalid method calls when there's an error signing in via LDAP.
* Improve validation of identifiers for users, spaces and rooms. Eliminates the possibility of conflicts between identifiers.
* Reorganized and improved the workers, especially the ones to send join request notifications. Prevent join request notifications from not being sent because other notifications crashed. Also improved the text in the join request emails a bit.
* Fix 404 on vendored images in production. Includes a fix for noty's `close.png` generating a 500 error.
* Improve creation of users when signing in via Shibboleth to prevent edge errors.
* More focus on the federated authentication on the login page.
* Use 3 resque workers by default instead of 1. Helps when jobs are being scheduled too often (e.g. check for whether a room is running or not).