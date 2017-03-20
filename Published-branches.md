This page contains a list of the features we've already published in our fork and it's current status regarding to the Ticketit project, although they may be incomplete or have many issues.

## Bug corrections
### Always notify user
* Branch: [0.2-notif](https://github.com/xaviqv/ticketit/tree/0.2-notif)
* Pull request: [#311](https://github.com/thekordy/ticketit/pull/311)
* Pending on 2017-03-08: Nothing
* **Old behaviour**: When an admin edits a ticket which assigned agent is different, comment or status notification is going to be send to the agent only.
* **Correction**: I modified this code, to make both user and agent receive notifications in this case.

## New features
### Autoassign parameter
* Branch: [0.2-auto](https://github.com/xaviqv/ticketit/tree/0.2-auto)
* Pull request: [#309](https://github.com/thekordy/ticketit/pull/309)
* Pending on 2017-03-07: Update related language file parameters

Adds an option when editing agent category belonging to let you choose if a specific agent is enabled to the autoassign functionality in a specific category. For a complete description please read [the pull request description](https://github.com/thekordy/ticketit/pull/309).


