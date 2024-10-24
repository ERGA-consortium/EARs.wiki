### Your task as an Assignee is to supervise the reviewing process, controlling that the steps are taken in the established way and providing moderation if needed.

The following is the order of events that should happen during the process:

1. After finishing the curation, a **Researcher** will produce the EAR pdf and open a Pull Request in the `ERGA-consortium/EARs` repo to get the assembly reviewed. The description of the PR should have a message starting with "Assembly review request" and providing ToLID, Species, Project and Affiliation.

2. When the PR is open, the **EAR-bot** will check the PR, add a tag based on the ERGA project and call one Assignee. The message should be:
```
Hi @{Researcher_GithubID}, thanks for sending the EAR of {Species}.
I added the corresponding tag to the PR and appointed @{Assignee_GithubID} as assignee.
I will contact a reviewer ASAP.
```

3. You (the **Assignee**) will receive a notification to go to the Pull Request (PR) because the Bot mentioned your GithubID. Your first task is to confirm that the Pull Request is correct, for that:

- **check that the tag was added and you appear in the Assignees list on the right**
- **check that the Assembly review request description looks ok (the four fields are correctly completed)**
- **check that the folder structure looks ok: click the files changed tab to see the path. It should be** `Assembly_Reports/{Species_name}/{ToLID}/{ToLID}_EAR.pdf`
- **check that there is only one file that the PR is trying to merge (one species per PR is the rule for being able to isolate one species/EAR per PR), and that the merge is to** `ERGA-consortium:main`
- **check that the PDF looks OK and that the link for the contact map file is reachable (you need to download the PDF for that, the link can't be accessed with GitHub's PDF viewer)**

4. **If everything is OK, click the wheel on the Reviewers list on the right and add your GithubID.** With this action, you are giving the good-to-go to the Bot to call the reviewer to check the EAR. **_Please notice that you are not the reviewer of the assembly, you are the reviewer of the process, the supervisor._**

5. The **Bot** will call a reviewer to start the reviewing process. If all goes OK during the review, you will be called again to merge the PR when the review is over. The message from the Bot should be:
```
Thanks @{Reviewer_GithubID} for doing the review.
I will add a new reviewed species for you to the table when @{Assignee_GithubID} gives a thumbs up and merges the PR ;)
```

6. You (the **Assignee**) will receive a notification to go to the Pull Request because the Bot mentioned your GithubID. At that moment, you will **check that everything is OK in the process and will also approve by leaving a final message like**:
```
Congrats on the assembly @{Researcher_GithubID}!
You are good to go to [upload the assembly to ENA](https://github.com/ERGA-consortium/ERGA-submission).
Thanks all, merging now.
```

7. After leaving the final message and having two approvals (the one from the reviewr and yours), **merge the PR to end the reviewing process.**


**_Please remind that you are the responsable for the reviewing process of this species. Both the **researcher** and the reviewer will contact you (by dropping a message in the PR) for any issue._** Be kind and remember that, like in every other working space, we follow the [ERGA Code of Conduct](https://www.erga-biodiversity.eu/_files/ugd/e31d74_5ce6c6aba0314a1da8f6d1cb17a078a7.pdf?index=true) during the reviewing process.
