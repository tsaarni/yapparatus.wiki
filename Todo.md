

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

* Optimize build and single build for output size


* New check to compiler? too wide, too tiny font

```

<Diagram id="startup-order" caption="Database migration steps at Keycloak startup." build draw={(d) => {
  const kc = d.actor("Keycloak startup", { id: "kc" })
  const jpa = d.box("JPA connection factory", { id: "jpa" })
  const lb = d.box("Liquibase", { id: "lb" })
  const change = d.box("EncryptRealmKeysChange", { role: "accent", mono: true, id: "change" })
  const db = d.cylinder("Database", { id: "db" })
  d.sequence([kc, jpa, lb, change, db], [
    { from: kc, to: jpa, label: "postInit", id: "postinit" },
    { from: jpa, to: db, label: "lock DATABASE", id: "lock" },
    { from: jpa, to: lb, label: "Keycloak changelog", id: "master" },
    { from: jpa, to: lb, label: "extension changelog", id: "custom" },
    { from: lb, to: change, label: "generateStatements", id: "generate" },
    { from: change, to: db, label: "select key rows", id: "select" },
    { from: change, to: lb, reply: true, label: "UPDATE statements", id: "statements" },
    { from: lb, to: db, label: "update + record", id: "apply" },
    { from: jpa, to: jpa, label: "Java migrations", id: "java" },
    { from: kc, to: kc, label: "bootstrap, PostMigrationEvent", id: "bootstrap" },
  ], { numbered: true, gap: 64 })
}}>
  <Step focus="postinit lock">Keycloak calls `postInit` on the JPA connection provider factory. It takes the `DATABASE` lock, a row lock on `DATABASECHANGELOGLOCK` with ID 1.</Step>
  <Step focus="master">Liquibase runs the Keycloak changelog, but only when the version in `MIGRATION_MODEL` differs from the server version.</Step>
  <Step focus="custom generate select statements">Liquibase checks the changelog of every JPA entity provider at every start. For a changeset that has not run, it calls the change, which reads the key rows and returns statements.</Step>
  <Step focus="apply">Liquibase runs the statements and records the changeset in one transaction.</Step>
  <Step focus="java">After the changelogs, and only on a version change, Keycloak runs its Java migrations (`MigrateToX`).</Step>
  <Step focus="bootstrap">Bootstrap creates or imports realms, then publishes `PostMigrationEvent`.</Step>
</Diagram>
```
* optimize the authoring guides
* change the authoring guide so that by default it propose to user to modify the doc, but not modify by default
* selection of text triggers the popup, which is obstructing view a bit. could it be drawn in bit different place (e.g. below) to make this less annoying 
* have the capability to export pages as pure markdown, diagrams as svg/png (for animated WebP?)
* built-in manual
* search over all pages (browser find is per page only)
* diagram compiler could give better guidance, e.g. how many pixels something is overlapping, so agent does not need to do trial-and-error so much
* switch fonts to something that do not need to be embedded, to save space on exports.

* sometimes there is error in diagram steps like this 
  > 1 warning in this diagram
  > STEP_ONLY_UNUSED fix is stepOnly, but no step focuses it. Focus it in a step, or remove stepOnly.