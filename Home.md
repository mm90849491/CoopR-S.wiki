SFU 2016 Summer - CMPT276 team project
---
For group discussion:

[CoopR&S proposal draft](https://docs.google.com/document/d/1q7z_U4W0ZkLjNLd2W1UN9zcDJTxRVDPDKzpF_t6wSeA/edit?usp=sharing)

For hand-in:

[Requirements and Specification Document](https://docs.google.com/document/d/1FynsBPZf7cn0RTB-InDG2r330nVPRtdtVublAJVgOx8/edit?usp=sharing)

Procedure of using Cloud9 with branching:

1. go to dashboard
2. click +, create a new workspace
3. name it something meaningful, like [project name]-[your name]
4. copy & paste the SSH GitHub link, if you don't know ours, it's git@github.com:mm90849491/CoopR-S.git , which is not the HTTPS one, to the Clone URL input box. This step will save your time from input username and password.
5. create workspace and you should see the Git structure is already there, or you are using the HTTPS link, repeat the previous steps until you get this stage right
6. type & enter in console: git pull origin <branch-name-you-want-to-download>
7. type & enter in console: git checkout -b <new-branch-name>
8. type & enter in console: git push origin <new-branch-name>

New branch is published on remote now, but it might be hard to see the arrow coming from the old branch to the new one. Do the following to make a harmless test commit, and same workflow for your work:

1. git pull origin <your-branch-name>
2. optional(you might do this once per someone sent a pull request, since I will do the merge for you, this is not necessary): git pull origin <updated-branch-name>
3. do file modification, do not create new file for testing, edit something like README.rdoc for testing
4. git commit -m 'a meaningful note'
5. do something more
6. git commit -m 'a meaningful note'
7. git push origin <your-branch-name>
8. check the branch status on GitHub