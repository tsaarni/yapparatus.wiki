diagrams

* notes sometimes got under sequence diagram lifelines.  consider if there is a generic problem with z order and what are the alternatives to solve this (e.g. add something to api, fix something in the api, just instruct agent with order of creation)

```
<Diagram id="ads-order" caption="Make-before-break order on one ADS stream when a route moves from cluster A to cluster B." build draw={(d) => {
  const envoy = d.box("Envoy")
  const contour = d.box("Contour")
  d.sequence([envoy, contour], [
    { from: contour, to: envoy, label: "Cluster B (CDS)", id: "cds" },
    { from: envoy, to: contour, label: "request ClusterLoadAssignment B", id: "eds-req" },
    { note: "B warms: waits for endpoints", over: envoy, id: "warm" },
    { from: contour, to: envoy, label: "ClusterLoadAssignment B (EDS)", id: "eds" },
    { from: contour, to: envoy, label: "RouteConfiguration → B (RDS)", id: "rds" },
    { from: contour, to: envoy, label: "Cluster A removed (CDS)", id: "remove" },
  ], { gap: 280, numbered: true, step: 64 })
}}>
  <Step focus="cds eds-req warm">The new cluster comes first. Envoy keeps it warming and asks for its endpoints.</Step>
  <Step focus="eds">The endpoints arrive, and the cluster can take traffic.</Step>
  <Step focus="rds">Then the route moves to the new cluster.</Step>
  <Step focus="remove">The old cluster is removed last.</Step>
</Diagram>
```

* while in "agent is working" mode, the UI can get out of sync if agent stops and never responds.  add stop button to get back to agent disconnected mode

* opus generates low quality headlines.  Add something like this in writing guide
```markdown
- Write a heading as a short noun phrase that names the topic, such as "Request hold" or
  "Configuration freeze". Do not phrase it as the question the section answers ("How a request
  is held", "What the extension captures"), as a claim ("The proxy cannot read the data"), or
  with a vague word that needs the section to explain it ("The idea", "A batch"). Two to four
  words are usually enough.
```

```markdown
- Headings are short, neutral noun phrases that name the topic: "Request hold", not
  "How a request is held" or "The hold".
```
