This page contains a list of the features we've already published in our fork and it's current status regarding to the Ticketit project, although they may be incomplete or have many issues.

## Bug corrections
### Always notify user
* Branch: [0.2-notif](https://github.com/xaviqv/ticketit/tree/0.2-notif)
* Pull request: [#311](https://github.com/thekordy/ticketit/pull/311)
* Pending on 2017-03-08: Nothing
* **Old behaviour**: When an admin edits a ticket which assigned agent is different, comment or status notification is going to be send to the agent only.
* **Correction**: I modified this code, to make both user and agent receive notifications in this case.

## New features
### Agent and Owner menu
* Branch: [0.2-agentper](https://github.com/xaviqv/ticketit/tree/0.2-agentper)
* Pull request: [#322](https://github.com/thekordy/ticketit/pull/322)
* Pending on 2017-03-23: Nothing

Description: 
* For Admin or Agent with agent_restrict=0: View new panel with lists of all agents including ticket counts. You can now choose an agent and tickets assigned to him/her will be listed (*1)
* For anyone except user: View new Owner buttons, where you can click and view in different lists the tickets I have created and the tickets that are assigned to me.
* Different title for tickets list deppending on chosen agent or owner.

(*1) Before this update, agent sees a list mixing the tickets where is the assigned agent and the tickets where he/she is the owner. In the parameter "agent_restrict", there is the following description: Restrict agents access to only their assigned tickets. With this in mind, with this update, any agent with agent_restrict=0 may see any other agent in the categories where current agent is and their tickets in these categories

Internal highlight changes:
* New scopes for Agent and Ticket models. Specially scopeVisible(), that filters any of these models deppending on user permissions
* Two new session variables 'ticketit_filter_agent' and 'ticketit_filter_owner' managed in new FiltersController

### Autoassign parameter
* Branch: [0.2-auto](https://github.com/xaviqv/ticketit/tree/0.2-auto)
* Pull request: [#309](https://github.com/thekordy/ticketit/pull/309)
* Pending on 2017-03-07: Update related language file parameters

Adds an option when editing agent category belonging to let you choose if a specific agent is enabled to the autoassign functionality in a specific category. For a complete description please read [the pull request description](https://github.com/thekordy/ticketit/pull/309).


