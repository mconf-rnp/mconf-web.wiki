## Current Development: Release 0.8

Planned for: ?

Planned features:

* Support for recordings: the application will show the list of recordings for a webconf room (in the user's home and in the webconference section in a space), the user will be able to select if the meeting will be recorded or not (as well as the duration and title of it), and also the inclusion of administration pages to see all recordings, edit, delete, etc.

See also:

* [Issues for this release](http://dev.mconf.org/redmine/versions/20).

## Stable Versions

### Release 0.7

Released: Dec 20th, 2012.

* Added SMTP configurations in the management area so that any SMTP account can be used (not only a Gmail account as before).
* Improved some pages to join web conferences from mobile clients.
* Users can now specify their ID during registration.
* When logging in via shibboleth, users can now associate their shibboleth account with an account that already exists in Mconf-Web.
* Users cannot modify their email address after registering.
* Added a configuration file to use logrotate (see [this commit](https://github.com/mconf/mconf-web/commit/89af50503c22a8f353d856b2e03d60241ced710b)).
* Added support for guest users in web conferences. Guest users is a feature currently only available in Mconf-Live. 
* Several small layout and bug fixes.

Update notes:

* The instructions to install Mconf-Web were updated to:
  * Use Ubuntu 12.04. 
  * Use a user different than `root` to access MySQL. We recommend a user named `mconf`, and the instructions to create this user are [[in the installation guide|Mconf-Web-Deployment-Manual]].
  * Set up logrotate, see [[this page|Mconf-Web-Deployment-Install-Logrotate]].

See also:

* [Issues for this release](http://dev.mconf.org/redmine/versions/2).
* [Source code changes](https://github.com/mconf/mconf-web/compare/v0.6...v0.7).

### Release 0.6

Released: Feb 7th, 2012.

* New directory structure for the language files. There's now a folder with the language name and several files for each language. Example: `config/locales/en/mconf.yml`.
* Mconf-Web is now using myGengo for translations. You can see the project page [here](http://gengo.com/string/p/mconf-web-1).
* New rake tasks `mconf:analytics:init` and `mconf:analytics:update` that fetch information from Google Analytics to show the number of pageviews for the spaces in Mconf-Web.
* The gem `whenever` is being used to setup the crontab. See more in the update notes.
* Updated `bigbluebutton_rails` to a version with support to BigBlueButton 0.8.
* Emails are now sent in the receiver's language (Issue 275).
* Added digest emails (with recent activity in the spaces) to be sent daily or weekly if requested by the user (Issue 287).

Update notes:

* Mconf-Web now uses `whenever` to generate/update the crontab.
  * The guides were updated to include the command to generate your crontab. See more in [[this page|Mconf-Web-Deployment-Guide-Whenever]].
  * Using `whenever` with RVM requires your to add the following line to your `~/.rvmrc` (if the file doesn't exist, create it):
    * `rvm_trust_rvmrcs_flag=1`
  * For more information check `whenever`'s [readme file](https://github.com/javan/whenever/blob/master/README.md).
* The `delayed_job` configuration file for `God` was updated. New file [here](https://github.com/mconf/mconf-web/blob/v0.6/config/god/delayed_job.god). In a deployment server this file is at `/etc/god/conf.d/delayed_job.god`
* `God` updated to version 0.12.1 and `Passenger` to version 3.0.11. To update see [[this page|Mconf-Web-Deployment-Install-Passenger]] and [[this page|Mconf-Web-Deployment-Install-God]].

See also:

* [Issues for this release](http://dev.mconf.org/redmine/versions/21).
* [Source code changes](https://github.com/mconf/mconf-web/compare/v0.5...v0.6).


### Release 0.5

Released: Nov 1st, 2011.

* `setup_conf.yml` is now optional and only used to create the seed data in the database.
* First version of the federated login using Shibboleth (Issue 198).
* Several parameters that were only configurable via `setup_conf.yml` or command line are now available in the website interface (in the "manage" area).
* Users can request a resend of the confirmation email if needed (to confirm their registration).
* Mconf-Web can be used with SSL (Issue 262).
* Better email and success notices when a webconference invitation is sent.

See also:

* [Issues for this release](http://dev.mconf.org/redmine/versions/22).
* [Source code changes](https://github.com/mconf/mconf-web/compare/v0.4.1...v0.5).


### Release 0.4

Released: Oct 7th, 2011.

* User rooms can be set as private (Issue 241).
* Layout changes in the homepage: focusing the spaces, now in the center.
* Layout fixes for Internet Explorer.
* Admin users can set other users as admins (Issue 165).
* `mconf-web-conf` version 0.3 with several changes: RVM is installed as multi-user and capistrano is not required anymore. (1)
* Using [god](http://god.rubyforge.org/) to monitor processes (only delayed_job currently). (2)
* Several other bug fixes.

Update notes:

* Due to the changes in (1) and (2), you'll need to do some additional configuration in your server to migrate to this version. You can see all the necessary steps in [[this wiki page|Mconf-Web-Deployment-Manual]] (search for RVM and god). If you have additional questions contact us in our mailing list.

See also:

* [Issues for this release](http://dev.mconf.org/redmine/versions/23).
* [Source code changes](https://github.com/mconf/mconf-web/compare/v0.3...v0.4).

#### Release 0.4.1:

Released: Oct 18th, 2011.

* Small adjustments in the installation scripts.

See also:

* [Issues for this release](http://dev.mconf.org/redmine/versions/24).
* [Source code changes](https://github.com/mconf/mconf-web/compare/v0.4...v0.4.1).


### Release 0.3

Released: Sept 5th, 2011.

* Fixes in the upload of documents, specially in the documents tab inside spaces.
* New FAQ and Help pages.
* Users now have only one permanent webconference room.
* Integration with Mconf-Mobile.
* Improved permission check for BigBlueButton rooms and servers (Issue 107).
* Added a feedback page that is shown when the user logs out of a webconference (Issue 188).
* Improvements in the script mconf-web-conf, specially to use Mconf-Web with Apache (Issue 190).
* Several other bug fixes and cleanup in the website.

See also:

* [Issues for this release](http://dev.mconf.org/redmine/versions/25).
* [Source code changes](https://github.com/mconf/mconf-web/compare/v0.2...v0.3).

### Release 0.2

Released: Jul 25th, 2011.

* Cleanup events (inside spaces). They will be a simple way to schedule conferences.
* Provide a VM with the development and production environments.
* Provide scripts to easily install Mconf-Web (development and production)
* Join conference URLs using the style: http://server/webconf/my-room
* Activity monitor to see what's happening in a BigBlueButton server.
* Other bug fixes, cleanup of broken features and usability issues.

See also:

* [Issues for this release](http://dev.mconf.org/redmine/versions/26).
* [Source code changes](https://github.com/mconf/mconf-web/compare/v0.1...v0.2).

### Release 0.1

Released: Jun 1st, 2011.

* Migration of VCC to Rails 3 (Issue 9)
* Branding of VCC to become Mconf-Web (Issue 11)
* First integration of BBB in Mconf-Web using `bigbluebutton_rails`.
  * Every space has a webconference room (Issue 25)
  * Users can create webconferences from their home page (Issue 26)
* First version in production and documentation on [[how to setup a production server|Mconf-Web-Deployment]]
* Several other bugs and features implemented.

See also:

* [Issues for this release](http://dev.mconf.org/redmine/versions/27).
* [Source code changes](https://github.com/mconf/mconf-web/compare/ging:master...mconf:v0.1).


## Other: Mconf-Web 2

This is a new version of Mconf-Web with *a lot* of refactoring in the code base and in the layout of the application. Also several features that were not really necessary (but were inherited from Global Plaza) are being removed, making the application easier to use and to maintain. There is no plan yet for when this new version will be available.

Planned for: ?

Planned features:

* An internal chat system (similar to how Gtalk works inside Gmail). This will allow users to chat inside Mconf-Web and easily invite people to conferences. In the future possibly a desktop client might also be implemented to interact with the chat inside Mconf-Web.

See also:

* [Issues for this release](http://dev.mconf.org/redmine/versions/1).