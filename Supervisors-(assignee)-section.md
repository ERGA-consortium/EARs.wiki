### Your task as the PR Assignee is to **supervise** the reviewing process, controlling that the steps are taken in the established way and providing moderation or giving a second opinion if needed.

The following is the order of events that should happen during the process:

1. After finishing the curation, a **Researcher** will produce the EAR pdf and open a Pull Request in the `ERGA-consortium/EARs` repo to get the assembly reviewed. The description (body) of the PR should have a message starting with "Assembly review request" and providing ToLID, Species, Project and Affiliation.


2. When the PR is open, the **EAR-bot** will check the PR, add a tag based on the ERGA project and run an **automatic pre-review** of the EAR: it reads the data stored inside the PDF, compares it with the PR text and checks that no section of the report is missing. The messages should be:
```
Hi @{Researcher_GithubID}, thanks for sending the EAR of {Species}.
I added the corresponding tag to the PR. I will check the EAR first, and once it passes I will contact a supervisor and a reviewer.
```
followed by a table titled **Automatic pre-review**. In that table, ❌ marks critical items, ⚠️ marks warnings for the supervisor and the reviewer to double-check, and ℹ️ marks things the bot could not confirm by itself (such as whether the link to the contact map opens the file).

If the EAR-bot detects any error in the PR (a missing field in the description, more than one file, a species name that doesn't match the PDF, a critical item in the pre-review...), it will flag the PR with the `ERROR!` tag and ask the Researcher for a fix. When the Researcher edits the description or uploads a new PDF, the bot checks again and removes the tag. The Pull Requests that are Error-flagged at this point have no supervisor yet: they will be monitored and handled by the repo admin.


3. If all checks are passed, the bot appoints you as the **Supervisor** (in the PR terminology, **assignee**). It picks a supervisor at random among the active supervisors from a different institution than the Researcher, and no confirmation is needed from you. You will receive a notification because the bot mentioned your GithubID:
```
Hi @{Supervisor_GithubID}, you are the supervisor of this assembly.
I will look for a reviewer now. If another supervisor takes over, just change the assignee.
```
If you can't supervise this PR, agree with another supervisor and change the assignee.


4. Your first task is to quickly double-check that the Pull Request looks correct. The bot has already checked the project tag, the four fields of the description, that the PR adds only one new PDF, that the species name matches the PDF, and that no section of the report is missing. What is left for you:
- **check that the PR comes from a separate branch (not the main branch), the submitters are asked to call this something like** `mHomSap1-EAR`
- **check that the folder structure looks ok: click the files changed tab to see the path. It should be** `Assembly_Reports/{Species_name}/{ToLID}/{ToLID}_EAR.pdf`
- **check that there are no conflicting commits and that the merge is to** `ERGA-consortium:main`
- **go through the warnings (⚠️) and notes (ℹ️) of the pre-review, and check that the PDF looks OK and that the link for the contact map file is reachable when the bot could not confirm it (you need to download the PDF for that, the link can't be accessed with GitHub's PDF viewer)**

If something is not right regarding those aspects, write what is wrong in the PR so the Researcher can fix it. You don't need to reply to the bot: it is already looking for a reviewer. **_Remember, you are not the reviewer of the assembly, you are the reviewer of the process, the supervisor._**


5. The **EAR-bot** will call a reviewer to start the reviewing process. It shows how the reviewer was picked (the list of eligible reviewers and their scores) and asks:
```
Hi @{Reviewer_GithubID}, do you agree to review this assembly?
Please reply to this message only with Yes or No by {date} at {time} CET
```
The reviewer has 3 working days to reply (weekends and 24 December to 1 January don't count). If they reply No or the deadline passes ("Time is out!"), the bot asks the next reviewer on the list. When a reviewer replies Yes, the bot formally requests their review and confirms that it appointed them. The bot only posts these messages on its own between 9:00 and 17:00 Berlin time on working days.

You (or any other supervisor) can also appoint a reviewer directly, as long as none has been appointed yet: write `@erga-ear-bot add reviewer @{Reviewer_GithubID}` in the PR, or use the Reviewers button on the top right of the PR. The bot will confirm that the reviewer "was assigned manually" and tell the reviewer it was asking that no reply is needed anymore.

If there is no reviewer left to ask, or something else goes wrong while looking for one, the bot adds the `ERROR!` tag and calls you:
```
Hi @{Supervisor_GithubID}, it looks like there is a problem with this PR that requires your involvement to sort it out.
```
In that case, find a reviewer and appoint them as explained above, then remove the `ERROR!` tag.


6. During the review, it may happen that you will interact a little more, not only at the beginning and the end. It is expected that at some point throughout the review you will have a quick look at the pretext maps to help the reviewer or give a confirmation about some comments.

Until the reviewer has submitted their first review, write your own messages in the Conversation tab and **don't use `Review changes`**: the bot takes the first review on the PR as the reviewer's (for its thank-you message and for the list of reviews).

When the Researcher uploads a new version of the PDF, the bot runs the pre-review again. If it finds a critical item, it adds the `ERROR!` tag until the Researcher fixes it.

If nobody comments, reviews or uploads a new PDF for 7 working days, the bot will remind you:
```
Ping @{Supervisor_GithubID},
Seven working days without any movements on this PR!
```
It reminds you again after 7 more working days. After 4 weeks without activity, the bot adds the `STALLED` tag, and the `DELAYED` tag if the Researcher hasn't answered in that time. `STALLED` is removed automatically when there is activity again; `DELAYED` must be removed by hand. While either tag is on, the reminders stop.


7. If all goes OK during the review, you will be called again to merge the PR when the review is over. The message from the Bot should be:
```
Thanks @{Reviewer_GithubID} for the review.
I will add a new reviewed species for you to the table when @{Supervisor_GithubID} merges the PR ;)

Congrats on the assembly @{Researcher_GithubID}!
Please make sure that the fasta file to upload to ENA is generated based on the final reviewed version of the assembly.

After @{Supervisor_GithubID} confirmation, you can start with the assembly submission to save time.
The PR will be merged only when the final version of the EAR pdf is available.
```


8. You (the **Supervisor**) will receive a notification to go to the Pull Request because the bot mentioned your GithubID. At that moment, you will **check that everything is OK in the process (same checks from the beginning again)** and leave a final message.


9. After leaving the final message, having the reviewer's approval, and everything else in order, **merge the PR to end the reviewing process.** When the PR is merged, the bot adds the review to the list of reviews, updates the reviewer's counts, adds a YAML file with the data of the report next to the PDF, and announces the assembly on Slack (ERGA-BGE only).

<br />

---
**Issues:** The bot should identify issues and add the `ERROR!` red tag to the PR to increase awareness. If the supervisor was already assigned to that PR, the bot will call the supervisor to help handle the particular issue.

Special case. If the Researcher closes prematurely the PR, the bot will add the `ERROR!` tag and call you:
```
Attention @{Supervisor_GithubID}!
The PR has been closed, but the reviewers will retain their working PR count in case it is re-opened.
If the PR is going to remain closed, please instruct me to clear the active tasks.
```
You should try to understand what's going on by asking the Researcher. If things can get sorted out and the Researcher re-opens the PR, then the bot will call you again:
```
Attention @{Supervisor_GithubID}!
The PR has been re-opened. Please check that everything looks OK.
```
Please take a look to see if everything looks right, and if so, remove the `ERROR!` tag.

If you check with the Researcher and the PR is going to remain closed, **you (the Supervisor) must write** `@erga-ear-bot CLEAR` to get all the reviewers in that PR released from their duties and all the tags in the PR cleared.

Updates of approved EARs. If a PR changes an EAR that was already approved instead of adding a new one, the bot adds the `EAR-UPDATE` tag and doesn't call a supervisor or a reviewer:
```
Hi @{Researcher_GithubID} this looks like an update of an approved EAR. I will flag the PR to call the attention of a supervisor to handle this :)
```
A supervisor should take it (assign yourself), check the change with the Researcher, and merge it. No reviewer is involved; when the PR is merged, the bot updates the YAML file next to the PDF.

<br />

**Bot commands for supervisors** (any supervisor can use them, in a comment on the PR):
- `@erga-ear-bot add reviewer @{Reviewer_GithubID}`: appoint a reviewer directly, on an open PR that doesn't have one yet.
- `@erga-ear-bot CLEAR`: on a closed PR, release the reviewers and clear all the tags.

<br />


**_Please remember that you are responsible for the reviewing process of this species. Both the **researcher** and the reviewer will contact you (by dropping a message in the PR) for any issue._** Be kind and remember that, like in every other working space, we follow the [ERGA Code of Conduct](https://www.erga-biodiversity.eu/_files/ugd/e31d74_5ce6c6aba0314a1da8f6d1cb17a078a7.pdf?index=true) during the reviewing process.
