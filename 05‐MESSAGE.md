## MESSAGE

> `MESSAGE` is used to define example conversation turns.

**Sample:**

```dockerfile
MESSAGE <role> <content>
```

### Roles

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

### System Message

The `system` role can also be used inside `MESSAGE` to provide system-level instructions.

> `MESSAGE system` provides an alternative way to specify a system message. `SYSTEM` is the dedicated Modelfile instruction for defining the system prompt.

### Few-shot Prompting

> `MESSAGE` is commonly used for **Few-shot Prompting**, a technique in which example inputs and outputs are provided to demonstrate the desired behavior.

For example:

```dockerfile
MESSAGE user Translate "Hello" to French.
MESSAGE assistant Bonjour.

MESSAGE user Translate "Good morning" to French.
MESSAGE assistant Bonjour.

MESSAGE user Translate "Thank you" to French.
MESSAGE assistant Merci.
```

The model uses these examples as guidance when responding to similar requests.

### Important Notes

- Multiple `MESSAGE` instructions can be used to construct a conversation.
- Messages are processed in the order they are defined.
- `MESSAGE` provides example conversation history; it does not permanently train or fine-tune the model.
- Example messages consume context tokens.
- `MESSAGE system` can be used as an alternative to `SYSTEM`.
- Only `system`, `user`, and `assistant` are documented valid roles for this instruction.
- The examples should be relevant to the task and demonstrate the expected response format and behavior.

---