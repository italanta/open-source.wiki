## <a name="commit"></a> Git Commit Guidelines

We have very precise rules over how our git commit messages can be formatted. This leads to **more
readable messages** that are easy to follow when looking through the **project history**. 

### <a name="commit-message-format"></a> Commit Message Format

Each commit message consists of a **header**, a **body** and a **footer**. The header has a special
format that includes a **type**, a **scope**, and a **subject**:

```
<emoji> <commit type>: <subject> <#issue number>
```

The commit contains a succinct description of the change: [Please don't forget to add emojis when writing commits](https://gitmoji.dev/)

   **Example:** `:art: style: Added styling to the submit button #10`

### Emoji Types
They allow us to rapidly see what type of change are happening to the codebase. It allows us to rapidly see the type of changes being made to the codebase

Each emoji has a meaning depending on type: 

- :truck:  means moving code around e.g. restructuring packages
- :art:  means frontend design changes
- :sparkles: means state level changes
- :rocket: means start of a new feature
- :lipstick: is often used as an alternative to :art:
- :wrench: means structural adjustments
- :horse: or :house: mean modelling
- :racehorse:  means performance
- :bug: means squatting a bug
- :package:  means creation of a new package
- :pencil: or :writing_hand: means documentation 

The full emoji list can be found here [gitemoji.dev](https://gitmoji.dev/)

### Commit Types

Must be one of the following:

* **feat**: A new feature
* **fix**: A bug fix
* **docs**: Documentation only changes
* **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing
  semi-colons, etc)
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **perf**: A code change that improves performance
* **test**: Adding missing tests
* **chore**: Changes to the auxiliary tools such as release scripts
* **build**: Changes to the dependencies, devDependencies, or build tooling
* **ci**: Changes to our Continuous Integration configuration

[Read Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

##### Sample Commit messages 


```
:bug: fix(autocomplete): don't show the menu panel when readonly Fixes #11231
```
_**Will be viewed as:**_

:bug: docs: Added application documentation #112


<br/>
In case you need to write a commit with contains more detailed information you can always write like the example below.

##### Sample Commit messages with body and footer

```
:rocket: feat(chips): trigger ng-change on chip addition/removal

- add test of `ng-change` for `md-chips`
- add docs regarding `ng-change` for `md-chips` and `md-contact-chips`
- add demo for ng-change on `md-chips`
- add demo for ng-change on `md-contact-chips`

Fixes #11161 Fixes #3857
```

**_Will be viewed as:_**

:rocket: feat(chips): trigger ng-change on chip addition/removal

- add test of `ng-change` for `md-chips`
- add docs regarding `ng-change` for `md-chips` and `md-contact-chips`
- add demo for ng-change on `md-chips`
- add demo for ng-change on `md-contact-chips`

Fixes #11161 Fixes #3857

<br/>
