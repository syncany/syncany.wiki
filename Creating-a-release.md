This is a page to remind us how to do a release. 

1. Run all tests on `develop`
2. Update the CHANGELOG: 
- References to issues
- Date of the release
3. Then run these commands; the rest should be Travis magic

```
git checkout develop
git flow release start 0.1.1-alpha
// Do some last minute changes
git flow release finish 0.1.1-alpha
git push --tags
git push
```