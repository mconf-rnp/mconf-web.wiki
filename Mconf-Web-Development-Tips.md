## Sending emails in development

E-mails are sent by `delayed_job`, so you must run it's daemon:

```bash
rake jobs:clear                 # if you don't clear, all emails stored in the delayed_job table will be sent
script/delayed_job start        # start 1 daemon
script/delayed_job stop         # to stop the daemon later
```