Changelog para a versão atualmente em produção.

Última revisão considerada: [ceddf73f](https://github.com/mconf-rnp/mconf-web/commit/ceddf73fa852939da622588e4b2c8900a171c9b5). Última atualização em 06/04/2015.

Lista de tarefas [aqui](http://dev.mconf.org/redmine/projects/mconf-web-rnp/issues?utf8=%E2%9C%93&set_filter=1&f%5B%5D=&c%5B%5D=tracker&c%5B%5D=status&c%5B%5D=priority&c%5B%5D=fixed_version&c%5B%5D=subject&c%5B%5D=assigned_to&c%5B%5D=updated_on&c%5B%5D=done_ratio&c%5B%5D=tags&group_by=) and [aqui](http://dev.mconf.org/redmine/projects/mconf-web/issues?utf8=%E2%9C%93&set_filter=1&f%5B%5D=&c%5B%5D=tracker&c%5B%5D=status&c%5B%5D=priority&c%5B%5D=fixed_version&c%5B%5D=subject&c%5B%5D=assigned_to&c%5B%5D=updated_on&c%5B%5D=done_ratio&c%5B%5D=tags&group_by=).


### 09/06/2015

* Allow sign in using email on LDAP. Now the user can enter the username or the email when signing in and both should work.
* Strip domain from usernames that are emails when creating LDAP users. Useful for LDAP instances that have values that are emails on the field used to get the user's username. So values as "user-name@my-domain.com" will generate the username "user-name".
* Use case-insensitive search for users on LDAP sign in.


### 06/04/2015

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


### 02/02/2015

* [#1334, #1303, #1051] Improve cropping of user avatars and space logos. Now images can be cropped without a fixed aspect ratio, making it easier to crop some types of images (e.g. small images).
* [#1414] Fix `(NoMethodError) "undefined method 'logo' for #<Space:0x007f417f1cb8e0>"`.
* [#1413] Made the form to resend confirmation instructions work properly when the user is signed in.
* [#1045] Added option for admins to confirm a user via interface. Currently only available for global admins.
* [#1416] Fix "CanCan::AccessDenied when accessing #invite and #index of join requests".
* [#1401] Automatically confirm users that sign in via shibboleth.
* [#1417] `News#index` is now only visible to people that can manage the space.
* [#1296] Better format in the `.ics` file for event invitations. Now it is created in the same way used for web conference invitations. Also includes a few improvements in the form to send event invitations.
* [#1063] Use internal routes to play recordings. Instead of adding links pointing directly to the recording hosted in the recording server, now it points to an internal route on Mconf-Web, that will redirect to the recording when accessed. With this we can add permissions control on who can access the playback page in the future.
* [#1361] Added a form for admins to register new users. Institution admins can also create users, that will be automatically put in the admin's institution.
* [#1043] Remove option for users to configure if notifications should be sent by email or private messages. Now notifications are always sent by email. Most of them already were being sent by email only, so that user option was not really in use.
* [#1430] Fix users not being confirmed after being approved.
* Fix issue with duplicated voice bridges. Increases the limit of rooms from 9999 (overall rooms in the db, not simultaneos) to 99999 (simultaneous). Now voice bridges are created by the web conference servers, not by Mconf-Web anymore.
* Fix importing and exporting of users profiles to vcard.
* Added missing translation of "Current Password" to pt-br.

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

### 20/10/2014

* [#1383] Use multiple regexes as institution's identifiers. Examples:
  * To match only "rnp.br" and nothing else:
    ```
rnp\.br
    ```

  * To match "rnp.br" or any other subdomain of it, including "test.rnp.br" and "lab.mconf.rnp.br":
    ```
(.*\.)?rnp\.br
    ```

  * To match both "rnp.br" and "test.rnp.br" and nothing else:
    ```
rnp\.br
test\.rnp\.br
    ```

  * A good place to test regexes and what they match: http://rubular.com/. Mconf-Web puts the regex in between a start of line (`^`)  and end of line (`$`), so set the regexes in this site as `^rnp\.br$`, for example.

* [#1379] Improve the identifiers suggested when creating a new user or space so that they are always valid. Also improved the hint in the identifier input to describe the characters that are supported.
* [#1385] Allow admins to limit the maximum number of users in a meeting. Works by setting the `max_participants` attribute of a room. (It's a soft limit: there's a small amount of time from the start of a join until Mconf-Web is able to detect that the user actually joined using the web conference server's API; if multiple users join at the same time, the limit might not be enforced.)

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


### 06/06/2014

* [#1225] Fix the number of users and spaces in management lists shown to institutional admins
* [#1079] Automatically set a user's institution when signing in via CAFe
* [#1239] Block shibboleth users from institutions that are not registered in the portal yet
* [#1231] Fix redirections when signing in from a few pages where it was redirecting to the wrong page
* [#1226] Consistent time zones for events
* [#1148] Improved permissions when joining web conferences in spaces: 1) only administrators of a space and the person that started the web conference will be moderators; 2) all members of a space can start a web conference in the space; 3) only administrators and the person that started the web conference can stop a web conference in the space.
* [#1257] New filter to restrict users that can login via LDAP
* Fix bugs when users tried to join a space
* Better inputs to select dates and times in events and web conference invitations: now it uses a javascript component to select a date and simple `<select>` tags to select a time.

### 15/05/2014

* [#1250] Fix user/space losing institution on save
* [#1107] Allow site admin to bypass user limit when approving users

### 16/04/2014

* [#1153] Allow admins to remove spaces completely, not only disable them.
* Added a "copy and paste" button to user's web conference rooms, to make it easier to copy the room's URL.
* Fix count for spaces in manage/spaces (wasn't considering disabled spaces).
* Better page when a user logs out of a conference. Now with a countdown to automatically close the window.
* Fix setting the record flag when a web conference is started. Was setting it always as `false`.
* Fix time zones for events, now consistent when editing and seeing an event.
* Improved the calendar to pick dates and times for events.

### 12/04/2014

* [#1188] Allow admins to remove the institution of a space/user.
* Fix search of events for users that are non-admins.
* [#1159] Improved the listing of events: now the number of events is consistent across all filters; the filters now always start on the first page.
* When a user clicks to register on an event, if the user is signed in, it will automatically register the user without asking for an email.
* Updating more missing translations for pt-br
* [#1215] Fix update of recordings. Recordings were not being fetched from the infrastructure due to a few bugs.
* [#1129] Added option to disable user registration. Users are then only able to login (with any method available, including local authentication, shibboleth or LDAP).
* Improved the visual of lists of events to be cleaner and with a bit more focus on the events' name.


### 27/03/2014

- [#1053] Reviewed all locales to match the translation to `pt-br` with the original `en` files.
- Fix time zone being always set to UTC when a new user registered. Now it is not set, then it will use the website's time zone until the user selects his own time zone.
- If a user is disabled and leaves a space that's left without any admin, disable the space.
- Now users can set a welcome message in all web conference rooms. Sets by default the default message, and allow the user to change it if desired.
- Improved the way the application prevents users from recording sessions if they are not allowed to (see c66a9a4).
- Fixed bug on user's home for institution admins.


### 06/03/2014

- [#1179] Improved the modal to invite people to web conferences. The form now has new inputs: start date, end date, title. It's cleaner and easier to use. Several things were improved in the back-end. The emails now also contain an .ics file attached with information about the meeting.
- [#1145] Links to recordings now open in a new page
- [#1054] Added a timeout to LDAP connections to prevent it from hanging for too long
- [#1076, #1077] When LDAP is enabled, it will always be used (the user cannot decide if he wants it or not). If the authentication fails, it falls back to the local authentication
- [#1055] A lot more error messages are being added to the logfile to several possible breaks in the LDAP authentication. However, the user will not see these errors: if the authentication via LDAP fails, the application will try to authenticate the user in the local database; if the latter succeeds, the user is signed in and will not see any error; if it fails, the user will see the error generated by the local authentication, not the error generated by the LDAP authentication. When the option to disable the local authentication (#1078) is implemented, it will be possible to enable only the authentication via LDAP, and so the user will see the errors generated by the LDAP authentication.
- [#1146] A lot of improvements when an administrator is editing other users. Now it is clear for him that his is editing other user and not himself.
- [#1083] Added labels showing the total of users/spaces found in the management lists of users/spaces.
- [#457] A lot of improvements in the join requests, specially in the pages where a user asks to join a space and in the page where a user invites other people to his space.
- [#275] Now all inputs that are used to search for users are using select2 (they won't preload users in the html anymore, everything is made with ajax).
- [#951, #952] Several improvements in institutions, specially in the organization and layout of some pages.  Now institutional administrators can also edit the spaces that belong to their institution.
- [#1071] Fixed issues with duplicated permalinks: when a user and a space had the same permalink
- Removed the button "details" from the list of servers, recordings and meetings; was unnecessary.
- Sidebar in the profile page moved to the left to get more focus.
- Several layout improvements: the lists (of users, spaces, etc.) are cleaner, the typography is better, and others.
- Better warning to users that have not confirmed their account yet. Now the warning won't bother the user in every single page load. It shows only in the home page and in the account page.
- Added buttons to cancel several modal windows.
- Fixed the layout of the modal used to edit and create news.
- [#1081] Added limitation in the number of users that can record in an institution
- [#1069] Allow administrators to edit the institution of spaces
- Other smaller bug fixes and improvements in the translations.

### 29/11/2013

* [#950] Automatically suggest a list of institutions when the user is setting his institution.
* [#954] Prevent errors when a user has no institution set.
* [#955] Limit the number of users a institution can have.
* [#957] Add search option in the list of spaces in the management area.
* [#958] Add search option in the list of users in the management area.
* [#1058] Allow global admins to change the institution of a user.
* Fix links to user profiles on recent activity items
* Fix wrong permissions for attachments
* Prevent crashes when sending invitations for a conference if the "internal message" checkbox was unchecked.
* Add option to disapprove users previously approved.
* Several visual improvements in the list of users, spaces and institutions in the management area.


### 14/11/2013

**Nota:** Primeira instalação da nova versão do portal web. A lista de mudanças na versão nova do portal e do que ainda está em desenvolvimento está [nesta página](https://github.com/mconf/mconf-web/wiki/Mconf-Web-RoadMap#current-development-release-20). Abaixo está a lista de coisas que são específicas para o portal da RNP, incluídas sobre as mudanças do portal base:

* [Overall list of changes for Mconf-Web](https://github.com/mconf/mconf-web/wiki/Mconf-Web-RoadMap#current-development-release-20)
* [#951, #952, #954, #950] Organized the users inside the application by institution. The user has to pick an institution when he is registering his account from a list of institutions that is controlled by the administrators. Spaces will belong to the institution of the user that created the space. Users can also be made administrators of an institution, with permissions to: edit the users in the institution, edit the spaces that belong to the institution and accept new registrations for users that selected his institution.


### 11/09/2013

* [#918] Fix wrong layout in the footer in some pages that prevented buttons from being clicked.
* [#908] Fix permission error when a user tried to update all of his recordings (in `/home/recordings`).
* [#972] Fix error on Shibboleth login for users that have accents in their name.
* [#973] Fix wrong name attributed to users on login via Shibboleth.

### 18/07/2013

* [#807] Added information about Mconf-Mobile in the "join from mobile" page.
* [#756] Use the correct locale to display success message when changing languages.
* [#630] Mark private messages as read when user clicks to read them.
* [#859] Fix missing translation when the list of attachments is empty.
* [#854] Fix wrong tags in the list of attachments when seeing the page as an anonymous user.
* [#815] Redirect to the page to ask permission to join a space when trying to access a private space you're not a member of.
* [#816] All links in the list of spaces now point to the space's home (not to the page to ask to join the space).
* [#809] Block invited users from creating a conference when accessing it using the moderator password.
* [#865] The page with the list of recordings of a private space is now only available to members of the space.
* [#763] Fix wrong error messages when a private message fails to be sent.
* [#820] The role "invited" in spaces is now functional and explained in the interface.

### 21/06/2013

* [#789] New pages to join the conference when invited, to make clear the separation between user login and user access to a room (that doesn't necessarily require a login but might require an access code).
* [#814] Redirect the user to the pages he was in when logging in (works when clicking in the "login" link in the top bar).
* [#821] Translated user roles in spaces ("Admin", "Member", "Invited").
* [#837] Change the name of the room when a user changes his login (affects the welcome message shown in the webconference).
* [#817] When a user tries to access the page to send a join request to a space he's already a member of he is redirected to the space's home page.
* [#829] Added a button to force meetings to be closed.
* [#808] When an anonymous user access a space he sees a simple button to join the conference instead of a button with a dropdown menu as shown to logged users.
* [#813] Fix errors when editing the name of a space.
* [#822] When a private space is created the webconference room is also created as private.
* [#774] Fix the tab webconference of public spaces requiring authentication for anonymous users.
* [#727] Replaced `simple_captcha` with `reCaptcha` in the registration form.
  * **Important:** Requires a reCaptcha key to be generated for you domain on http://www.google.com/recaptcha/whyrecaptcha (Click in "Sign up Now!") and configured in the management page of Mconf-Web, otherwise the registration form will have no captcha validation.

### 06/06/2013

* [#812] Fix unclosed \<b\> tags in the user's home page.
* [#724] Fix error when sending webconference invitations to multiple emails.
* [#718] Rooms that belongs to disabled users or spaces cannot be accessed.
* [#766] Fix bug causing errors when trying to update a space (name, description, logo, etc).
* [#731] When a user tried to accept and invitation to join a space he was asked to create a new account, now he can only login or create an account in the default registration page.
* [#728] Fix huge horizontal scroll bar when uploading profile picture.
* [#737] Minimum length for user's login and room's param is now 1 char.
* [#530] Add options to configure an external help page.
* [#726] Mark the required fields in the registration.
* [#725] Split "Register / Login" links at the top menu in two separate links.
* Updated translations.

### 10/05/2013

* First version.