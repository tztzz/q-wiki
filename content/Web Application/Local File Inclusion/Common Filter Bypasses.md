---
tags:
    - lfi
    - filter
---

Sometimes the application uses a simple string-replace filter which can be either bypassed by duplicating the input, or by converting the intput using the URL encoding scheme.

| Filter | Bypass   |
| ------ | -------- |
| `../`  | `....//` |
| `../`  | `%2e%2f` |

