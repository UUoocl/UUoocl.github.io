---
{"dg-publish":true,"dg-path":"Chataigne/Keynote","permalink":"/chataigne/keynote/","title":"Keynote Community Module","tags":["chataigne"],"noteIcon":null,"created":"2026-12-12T12:12:07.889-05:00","updated":"2026-12-12T12:22:12.760-05:00","dg-note-properties":{"status":"draft","tags":["chataigne"],"title":"Keynote Community Module"}}
---




```base
formulas:
  Untitled: ""
  Untitled 2: ""
  Untitled 3: file.links.length
  Active links: file.links.filter(value.asFile().properties.status == "active").length
properties:
  formula.Untitled 3:
    displayName: Link count
views:
  - type: table
    name: View
    filters:
      and:
        - note["cc-project"] == true
    order:
      - file.name
      - formula.Untitled 3
      - formula.Active links
    sort:
      - property: formula.Untitled 3
        direction: DESC
      - property: file.links
        direction: ASC
    columnSize:
      formula.Untitled 3: 135
      formula.Active links: 120

```
