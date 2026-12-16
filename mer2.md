# mermaid lab

```mermaid
graph TD
  A["<img src=x onerror=void(1)> MA"] --> B
  click A href "javascript:void(1)" "tip"
  click B call void(0)
  B["<a href='javascript:void(2)'>MB</a>"]
```

```mermaid
%%{init: {"securityLevel":"loose","flowchart":{"htmlLabels":true}}}%%
graph LR
  C["<b>MC</b><iframe src=x></iframe>"] --> D["<svg onload=void(3)>MD"]
  click C href "javascript:void(3)"
```

```mermaid
sequenceDiagram
  participant X as <img src=x onerror=void(4)>
  X->>Y: <script>void(5)</script> ME
  link X: Doc @ javascript:void(6)
```
