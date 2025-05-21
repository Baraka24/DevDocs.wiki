To release version v2.4.2 containing only **two specified commits** (presumably security fixes) on top of v2.4.0, follow these steps:

1. Getting the latest code
```
git fetch upstream
```

2. Create a new branch from v2.4.0:

```
git checkout -b release-2.4.2 v2.4.0
```

3. Cherry-pick specified commits:

```
git cherry-pick abc123 def456
```

4. Add and Commit your changes and push your branch from which you will release

```
git add .
git commit -m "Bump version to v2.4.2" 
git push -u upstream release-2.4.2
```

