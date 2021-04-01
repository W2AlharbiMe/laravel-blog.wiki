### Git commit message convention
```
[!type](<?scope>): <subject>
```
#### the "type" is required and must be one of the following mentioned below!
- build: Build related changes (eg: npm related/ adding external dependencies)
- chore: A code change that external user won't see (eg: change to .gitignore file or .prettierrc file)
- feat: A new feature
- fix: A bug fix
- docs: Documentation related changes
- refactor: A code that neither fix bug nor adds a feature. (eg: You can use this when there is semantic changes like renaming a variable/ function name)
- perf: A code that improves performance
- style: A code that is related to styling
- database: any change have been made in database folder
- test: Adding new test or making changes to existing test

#### the "Scope" is optional and must be one of the following mentioned below!
- auth: a code related to the authentication process
- blade: a new blade page have been added or a change to a blade file
- comp: change or new blade component
- mix: change have been made to `webpack.mix.js`
- config: change in configurations
- middleware: a new middleware have been added or a change to middleware
- web: a change or a new code have been added to `web.php`
- migration: a new migration have been added or changed existing migration
- factory: a new factory have been added or changed existing factory
- seed: a new seeder have been added or changed existing seeder
- f (number-identifier): group related features commits **(it's only work if the commit have [feat] type)**


#### "subject"
- use imperative, present tense (eg: use "add" instead of "added" or "adds")
- don't use dot(.) at end
- don't capitalize first letter


for more refer to: https://dev.to/i5han3/git-commit-message-convention-that-you-can-follow-1709
