## MESSAGE

> `MESSAGE` is used to define example conversation turns.

**Sample:**

```dockerfile
MESSAGE <role> <content>
```

|    Role     | Target                |
| :---------: | :-------------------- |
|   `user`    | User Sample Message   |
|  `system`   | System Message        |
| `assistant` | Model Sample Response |

```dockerfile
MESSAGE user Hello.
MESSAGE assistant Hi. How can I help you?
```

> This feature provides example conversations that guide the model toward a desired response style.

---