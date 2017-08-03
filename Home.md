Welcome to the issuebranch wiki!
### Create an  Branch from the Issue Number

Mae sure these ENV Var. are available: 
```shell
ISSUE_BACKEND=github
ISSUE_BACKEND_API_KEY=<key>
ISSUE_BACKEND_USER=openslate
ISSUE_BACKEND_REPO=openslate
```
To 
```shell
python3 $(which issue-branch) <issue_number>
```