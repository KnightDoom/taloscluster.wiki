To force a HelmRelease reconciliation, you could use a combination of the suspend and resume commands.
```
flux suspend hr my-helmrelease -n myhelmrelease-ns
```
output:
```
► suspending helmreleases my-helmrelease in myhelmrelease-ns namespace
✔ helmreleases suspended
```

Resume HR
```
flux resume hr my-helmrelease -n myhelmrelease-ns
```
output
```
► resuming helmreleases my-helmrelease in my-helmrelease-ns namespace
✔ helmreleases resumed
◎ waiting for HelmRelease reconciliation
```