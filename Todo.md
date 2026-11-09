authoring

* github / jira links: add instructions to add links when possible in authoring guide
* when referring to external files, include line range in link when some part of the code is relevant (authoring guide)
* add tab groups (e.g. install command for pnpm, npm...)
* add comparison table (old vs new)

diagrams

* add arbitrary tags like new/old
* add support for protocol field / data visualization / text highlight etc

ux

* add multiple documents per project and easy way to serve them
* when both chat and document window are long, the chat and page scrollbars are shown at the right border side to side and it gets confusing
* copy&paste prompt should have full path to yap project

install

* add npm instructions

```yaml
allowBuilds:
  yapparatus@git+https://github.com/tsaarni/yapparatus.git: true
  esbuild: true
```