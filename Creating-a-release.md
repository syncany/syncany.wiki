This is a page to remind us how to do a release. 

```
git checkout develop
git flow release start 0.1.1-alpha
// Do some last minute changes
git flow release finish 0.1.1-alpha
git push --tags
git push
```