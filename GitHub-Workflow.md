The following is the suggested workflow to contribute via GitHub using Forking and Pull Requests (https://help.github.com/articles/using-pull-requests/).

1. Fork the project to your own account on the GitHub website

2. Clone your fork of the project: `git clone git://github.com/youraccount/yourprojectname`

3. Configure the upstream repo: `git remote add upstream git://github.com/tiku01/oryx-editor`

4. Create a branch for changes (actually, create one branch for each topic or set of changes belonging to a feature/bugfix/etc.): `git checkout -b myDevBranch`

4.1 Now make and test changes within such a branch until you consider the feature/bugfix ready to get merged back to the project

4.2 To prepare a pull-request when you think you have finished your work, rebase your fork (remember to commit outstanding changes first)
```bash
git checkout master
git pull upstream master
git rebase master myDevBranch
git push origin master
```

4.3 Now push the - now clean - branch: `git push origin myDevBranch`

4.4 Finally use the GitHub website to create a pull-request for your branch (while using base:master select head-branch:myDevBranch). Provide a title identifying the fix/feature/change and within the description do describe how you fixed/implemented it.

After this wait for your changes to get reviewed. You will probably receive according comments on your pull-request. 

## Maintainer Notes

As a maintainer one can test such pull-request as follows ...

Create branch and switch to it (you can choose the name for it): `git checkout -b remoterepo-fix master`

Get changes from Pull-Request (take remote-repo and project-name from the pull-request here): `git pull https://github.com/remote-repo/project.git remote-branch`

Now you have that code and may test it. If fine, one can merge the pull-request from the command-line:
````
git checkout master
git merge --no-ff gautamsawala-json_import_fix
git push origin master
````
As an alternative, the web-site provides a button to merge pull-requests.