Welcome to the issuebranch wiki!
### Create an  Branch from the Issue Number

Bases new branch on Origin Master.

Mae sure these ENV Var. are available: 
```
pip install -U .
pip install functools32
```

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