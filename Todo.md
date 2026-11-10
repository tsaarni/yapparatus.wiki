authoring

* github / jira links: add instructions to add links when possible in authoring guide
* when referring to external files, include line range in link when some part of the code is relevant (authoring guide)
* add tab groups (e.g. install command for pnpm, npm...)
* add comparison table (old vs new)

diagrams

* add arbitrary tags like new/old
* add support for protocol field / data visualization / text highlight etc
* This draws the alert dot below the grid

```
<Diagram id="escaped-value" caption="Escaping makes each literal % one byte longer." draw={(d) => {
  d.record([
    ["In the HTTPProxy\t100%\t4 bytes", { id: "httpproxy-short" }],
    ["Sent to Envoy\t100%%\t5 bytes", { id: "envoy-short" }],
    ["In the HTTPProxy\t8193 × %\t8193 bytes", { id: "httpproxy-long" }],
    ["Sent to Envoy\t8193 × %%\t16386 bytes", { id: "envoy-long", role: "warning" }],
  ], { title: "A header value before and after escaping", header: "where\tvalue\tlength", mono: true, id: "escaping" })
}} />
```

ux

* add multiple documents per project and easy way to serve them
* when both chat and document window are long, the chat and page scrollbars are shown at the right border side to side and it gets confusing
* copy&paste prompt should have full path to yap project
* C++ code included as except does not get highlighted
```
<Listing id="envoy-latin1" caption="Envoy switches RE2 to Latin-1 mode.">
<Excerpt from="/-/files/envoy/source/common/common/regex.cc" start="RE2::Options initRe2Options() {" />
</Listing>
```
* When including highlighted code snippets, the highlighted line is little bit intended

install

* add npm instructions

```yaml
allowBuilds:
  yapparatus@git+https://github.com/tsaarni/yapparatus.git: true
  esbuild: true
```