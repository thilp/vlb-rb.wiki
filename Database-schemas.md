Several distinct databases are used by [VikiLinkBot (vlb)](Home): one for the [core configuration](Config), and one for each vlb service requiring persistent storage (e.g. logging, authentication). Each database is accessible only by its corresponding service.

## Core configuration

<table>
  <caption>Table: interfaces</caption>
  <thead>
    <tr><th>Field name</th><th>Field type</th><th>Description</th><th>Introduced in version</th></tr>
  </thead>
  <tbody>
    <tr><td>id</td><td>integer</td><td>Primary key.</td><td>3</td></tr>
    <tr><td>name</td><td>string</td><td>User-readable name for this interface (e.g. "IRC", "shell").</td><td>3</td></tr>
    <tr><td>activated</td><td>boolean</td><td>Whether vlb will connect to this interface.</td><td>3</td></tr>
  </tbody>
</table>