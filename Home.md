# Dev Library

## TODO

good docs and presentations
* google presentation - use new darkened background image for different "sections" of talk, [e.g. this](https://speakerdeck.com/notwaldorf/contributing-to-chromium)
  * animated gifs inside presentation using licecap
* markdown + JIRA formatting: headers, code blocks, inline code, separators
* adding screenshots to pull requests
* google docs tricks: ctrl+shift+8 for unordered lists, ctrl+shift+7, ctrl+\, ctrl+k


dotenv production setup

```
set :linked_files, %w{config/database.yml .env}
# on production, add /shared/.env
```

tips

* rbenv: bundle install --path .bundle
* chrome devtools - device mode top left icon
* github diff ?w=1
* git exclude *.swp locally instead of in gitignore https://help.github.com/articles/ignoring-files/#explicit-repository-excludes
* html - table colgroup to dedupe grid width specification between thead and tbody
* chrome dev tools - right click console.log object, "store as global variable"!!!
* bonjour - access local development server with `your-computer-name.local:3000`

migrate

* migrate [dev tips](https://docs.google.com/document/d/1Fl5djNt9fjS6Isqh9yP3CMkiFZWdEsdqYivsgsAGmDk/edit)
* migrate [interviewing 2014 (partially)](https://docs.google.com/document/d/1eeQeC_6JBAwq5XHif9RDQsmoql9N9__3m-G7iLqr3VU/edit#heading=h.ey9evw8lbw8r)


## Reference

* [[Design Resources|Design-Resources]]
* [[Process and Tools Playbook|Process-and-Tools-Playbook]]
* [[IE8 Debugging with Virtualbox|IE8-Debugging-with-Virtualbox]]

## Guides

* [[Rails Setup|Rails-Setup]]
* [[Deploying Rails to a VPS|Deploying-Rails-to-a-VPS]]
* [[Jekyll Setup|Jekyll-Setup]]
* [[Syntax Highlighting Setup (JSHint and CoffeeLint)|Syntax-Highlighting-Setup]]


## [[Dev Tips|Dev-Tips]]

Web:

* [[Rails|Rails-Tips]]
* [[Postgres|Postgres-Tips]]
* [[CSS|Css-Tips]]

Tools:

* [[Vim|Vim-Tips]]
* [[Sublime Text|Sublime-Text]]
* [[iOS Development|iOS-Development]]
* [[Android|Android-Development]]
* [[Photoshop|Photoshop-Tips]]

OS:

* [[Ubuntu|Ubuntu-Tips]]
* [[Mac OSX|Mac-OSX]]
* [[Windows]]

## Rails Gems / Techniques

* Making transactional update to multiple models in a controller: wrap in a begin block and rescue on ActiveRecord::RecordInvalid, add transaction in the begin
* Declare `inverse_of` for nested attributes associations
* Declarative frontend, e.g. for users logged-in vs not logged in: use data attributes for alternatives and render with JS
* Copy raw SQL to rails dbconsole, add EXPLAIN ANALYZE in front, then paste result to http://explain.depesz.com
* [binding.pry](https://github.com/pry/pry) in Rails code and tests
* Timecop for changing time while testing
* gem to split stylesheet into 2 parts for IE8
* progress_bar for rake tasks
* [paper_trail](https://github.com/airblade/paper_trail) for versioning model data
* presenters that store cache keys
* can use nested layouts, content_for
* pluck(:attribute)
* Use Rails.cache.clear in staging envs to refresh view caching

