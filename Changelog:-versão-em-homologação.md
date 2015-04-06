Changelog para a versão atualmente em homologação. Inclui apenas as diferenças entre a versão em produção e a versão em homologação, que é normalmente mais atual. Para o changelog completo ver [[versão em produção|Changelog:-versão-em-produção]].

Última revisão considerada: [1bbc01da29](https://github.com/mconf-rnp/mconf-web/commit/1bbc01da29cd7fec6c690fe163da7ca1e3614ff4). Última atualização em 30/03/2015.

### 30/03/2015

* [#1532] Joining a conference in a tablet was opening the desktop client instead of the mobile client.
* [#1482] Improve the options to playback/download recordings. Now they have tooltips and the "download" type will always download the recording instead of playing it in the browser.
* [#1530] Fix notifications not being sent when a user responds to a join request or an invitation.
* [#1140, #1141] Now the application fetches and stores default web conference configurations, so the list of layouts is automatically updated to match the list in the web conference server.
* [#1297] Now all emails use a default layout (very simple, only texts, links and the signature) and their contents were reviewed.
* [#1522] Use complete links in some important links in emails, so users can copy the link if clicking on it doesn't work.
* [#1153] Allow admins to permanently remove spaces (not only disable them).
* [#1481] Web conference rooms of private spaces are now created as public.
* [#1472] Fix permission error when a global admin tried to join a room in a private space. Now he will be able to join the room as attendee without having to enter a password.
* [#1469] Remove unnecessary emails when a user is registered by an admin and the flag "require admin approval" is set.
* [#1050] Recent activity items are not created anymore when objects are updated but no information was changed (e.g. editing a post without changing its content).
* [#978] Filter the types of images supported for logos. For now it only filters that the file should be an image, but not the type of image it can be.
* [#1289] Require email confirmation when anonymous users register in an event. Also sends a link the user can use to cancel his registration in the event.
* [#1220] Show login options when anonymous user is registering in an event, so he can choose to sign in or register anonymously.
* [#1290] Allow people to cancel their participation in an event.
* [#1052] Show only activities done by the user in his profile. Previously was showing all activity related to the user (that were not necessarily done by him/her).
* [#1039] Show two ordering options in the list of spaces: by relevance and by name. The relevance ordering will first sort the spaces with the most recent activities and then sort by number of activities.
* [#871] Use default error messages on "forgot password" and "resend confirmation instructions" forms. Prevents people from finding out if a given email is registered on the database or not, for security reasons.
* [#1511] Don't remove a user's posts when the user is removed. Posts will still appear in the application but will be shown as posted by a "removed user".
* Create a recent activity when the logo of a space is updated.
* Update the footer copyright date to show the current year.
* A few fixes and escapes to improve security.

### 12/03/2015

* [#1466] Added the flag "allow to record" in the user registration form.
* [#1458] Fix invitations to join a space sent by global admins on spaces they were not admins of.
* [#1455] Redirect to the sign in page when a user that is not signed in access a join request.
* [#521, #1214] Expire sessions after 60 minutes.
* [#1333] Upgrade to ruby 2.2.0.
* [#1412] Unification of the mechanism used to send notifications. Now they all use recent activities and resque workers.
* [#1421] Change the subject on emails sent by devise to include the site's name, as used on all the other emails.
* [#1307] Now hovering some dates will show the exact day and time when the event occurred. (Any activity in the list of recent activities has a date when occurred, that is showed as "2 months ago". Hovering this will show the exact value: "March 10, 2015 15:02".)
* [#1276] Prevent upload of attachments with the same name to a space.
* [#1275] Create a recent activity when an attachment is uploaded.
* [#1420] When a user is not signed in and access a page he has no access to, the user is now redirected to the sign in page instead of receiving a permission error (403).
* [#1413] Make the "resend confirmation email" page work as it should when a user is signed in.
* [#1424] Fix wrong command to stop resque workers. Was leaving several "zombie" workers when the application was restarted.
* [#1082] Prevent crashes in production when an image is not found.
* [#1436] Remove the link between a space's visibility and its web conference room's visibility. Now public spaces can have private rooms and private spaces can have public rooms.
* [#1173] Better control over disabled resources. Prevent users from accessing things related to disabled spaces or disabled users.
* Fix download of all attachments in a zip file.
* More translations and fixes to some wrong strings.
* Added translation to es-419 (Spanish from Latin America). Disabled by default.

Notes:
* Requires an update in the config files of Monit for #1224.
* Requires an upgrade to ruby 2.2.0 for #1333.
  * Requires a reinstall of Passenger.