Changelog para a versão atualmente em homologação. Inclui apenas as diferenças entre a versão em produção e a versão em homologação, que é normalmente mais atual. Para o changelog completo ver [[versão em produção|Changelog:-versão-em-produção]].

Última revisão considerada: [73d889a76f](https://github.com/mconf-rnp/mconf-web/commit/73d889a76fdc807b37efd18acde8b2edd3490a87). Última atualização em ??/01/2015.


### 21/01/2015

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
* [#1043] Option to change notifications from "by email" to "private message" wasn't working, since most notifications were being sent by email only. This option was now removed and all notifications are sent by email.
* Fix issue with duplicated voice bridges. Increases the limit of rooms from 9999 (overall rooms in the db, not simultaneos) to 99999 (simultaneous). Now voice bridges are created by the web conference servers, not by Mconf-Web anymore.
* Fix importing and exporting of users profiles to vcard.
* Added missing translation of "Current Password" to pt-br.


