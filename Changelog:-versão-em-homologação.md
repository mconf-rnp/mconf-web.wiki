Changelog para a versão atualmente em homologação. Inclui apenas as diferenças entre a versão em produção e a versão em homologação, que é normalmente mais atual. Para o changelog completo ver [[versão em produção|Changelog:-versão-em-produção]].

Última revisão considerada: [e1c9ad6a0c](https://github.com/mconf-rnp/mconf-web/commit/e1c9ad6a0ced4a775d45dd91f7c68235764cd3d5)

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
* Improve validation identifiers for users, spaces and rooms. Eliminates the possibility of conflicts between identifiers.
* Reorganized and improved the workers, especially the ones to send join request notifications. Prevent join request notifications from not being sent because other notifications crashed. Also improved the text in the join request emails a bit.

_Implementado mas não no ar_:

* Fix 404 on vendored images in production. Includes a fix for noty's `close.png` generating a 500 error.
* Improve creation of users when signing in via Shibboleth to prevent edge errors.
* More focus on the federated authentication on the login page.
* Use 3 resque workers by default instead of 1. Helps when jobs are being scheduled too often (e.g. check for whether a room is running or not).