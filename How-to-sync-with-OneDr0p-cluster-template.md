Reference: https://github.com/onedr0p/cluster-template/discussions/838


### create a file called latest-template.sha for the latest merged branch point (or point where template was used)


Add the template as remote (only required once)
```
git remote add template https://github.com/onedr0p/cluster-template.git
```

Fech the changes
```
git fetch --all
```

Branch:
```
git cherry-pick --no-commit --allow-empty $(cat latest-template.sha)..template/main

```

start cherry picking 

```
git status
git commit
git push
```
```
git cherry-pick --continue
```
Finally, update the latest template to latest rev
```
git ls-remote template HEAD | awk '{ print $1}' > latest-template.sha
```