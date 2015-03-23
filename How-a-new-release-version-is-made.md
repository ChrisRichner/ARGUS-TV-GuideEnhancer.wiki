###Build
- [git flow](http://danielkummer.github.io/git-flow-cheatsheet/) start release
- update assembly version info
- move msi Upgrade Id to UpgradeCode
- create new guid for Upgrade Id
- [git flow](http://danielkummer.github.io/git-flow-cheatsheet/) finish release
- create setup
- upload setup & change log (git log --oneline --decorate --color) to github.com

###Announce the release in the forum
```
Argus-TV Guide Enhancer v2.3.x available now!

[b]Changelog[/b]

[list]
[*]Soft refactoring
[*]Update README.md
[*]Unit Test TestAgathaChristiesMarple added
[*]Old unit tests reactivated
[*]Added remark to README.md to avoid ( #10 Service won't start when seriesMap uses umlauts)[/list]

Download -> https://github.com/ChrisRichner/ARGUS-TV-GuideEnhancer/releases/tag/v2.3.x

Don't hesitate to contact me in case of issues or questions 

Enjoy
```