authoring


diagrams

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

ui & ux

* add multiple documents per project and easy way to serve them
* when both chat and document window are long, the chat and page scrollbars are shown at the right border side to side and it gets confusing
* copy&paste prompt should have full path to yap project
* Included external excerpts do not get highlighted (e.g. c++, proto...)
```
<Listing id="envoy-latin1" caption="Envoy switches RE2 to Latin-1 mode.">
<Excerpt from="/-/files/envoy/source/common/common/regex.cc" start="RE2::Options initRe2Options() {" />
</Listing>
```
* When including highlighted code snippets, the highlighted line is little bit intended


* Record's right side is missing
```

<Diagram id="weight-cases" caption="Weights from an HTTPProxy route as Envoy receives them, without the checks." draw={(d) => {
  const h1 = d.record(["a\t4294967296", "b\t1"], { title: "HTTPProxy weights", header: "service\tweight", mono: true, id: "proxy-truncated" })
  const e1 = d.record([["a\t0", { category: "Changed silently" }], "b\t1"], { title: "Envoy weights", header: "service\tweight", mono: true, id: "envoy-truncated" })
  const h2 = d.record(["a\t4294967295", "b\t1"], { title: "HTTPProxy weights", header: "service\tweight", mono: true, id: "proxy-sum" })
  const e2 = d.record(["a\t4294967295", "b\t1", ["sum\t4294967296", { category: "Rejected by Envoy" }]], { title: "Envoy weights", header: "service\tweight", mono: true, id: "envoy-sum" })
  d.equalWidth([h1, e1, h2, e2])
  const r1 = d.row([h1, e1], { gap: 120, align: "start" })
  const r2 = d.row([h2, e2], { gap: 120, align: "start" })
  d.column([r1, r2], { gap: 48, align: "start" })
  d.arrow(h1, e1, "to uint32")
  d.arrow(h2, e2, "to uint32")
}} />
```

install

* add npm instructions
