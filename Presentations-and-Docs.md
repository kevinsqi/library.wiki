* Code presentations? https://github.com/thejameskyle/spectacle-code-slide

## Markdown

Can embed images directly into markdown file with base64 data-uri:

```
![diagram][contribution_flow_diagram]

...other stuff...

[contribution_flow_diagram]: data:image/svg+xml;base64,PHN2ZyBpZD0ibWVybWFpZC0xNTM3MzA2MTI5ODEwIiB3aWR0aD0iMTAwJSIgeG1sbnM9Imh0dHA6Ly93d...
```

## Keynote / OSX presentations

* Use iPod touch + some remote app to control presentations?

## Google Presentations

* animated gifs inside presentation using licecap
* use new darkened background image for different "sections" of talk, [e.g. this](https://speakerdeck.com/notwaldorf/contributing-to-chromium)
* left to right transitions 0.2s
* progress indicators?
* images, less text
* you can set global styles


## Google Docs

* Consistent nice header styles - set default, update, and apply defaults. Colorized h2/h3?
* Gray things out, not strikethrough. Choose a consistent gray shade.
* Ctrl+K links
* Ctrl+\ clear formatting
* Unordered lists `ctrl+shift+8` (and ordered `ctrl+shift+7`)
* Add line separators
* Highlight with yellow background color

## JIRA

* JIRA formatting: headers, code blocks, inline code, separators

## Github

* Adding screenshots to pull requests
* ?w=1
* Wiki - autogenerate table of contents on a page:
  ```
  :toc:
  :toc-placement: manual
  toc::[]
  ```