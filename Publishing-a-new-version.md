Description of the process to publish a new version
* ensure that all test are green on your development branch
* ensure `version.ts` contains the new version (TODO automate this)
* ensure `Readme.md` is up to date
* ensure `Changelog.md` is up to date (TODO)
* local checkin
* create new npm version
`npm version minor -m "milestone x.y"`
* push to github
`git push`
* create pull request
* merge pull request 
* wait for green travis feedback
* checkout master
`git checkout master`
* publish the new version on npm
`npm publish`
