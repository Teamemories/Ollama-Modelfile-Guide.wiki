## DRAFT

> `DRAFT` specifies the local draft-model weight files used for speculative decoding.

A draft model is a smaller or otherwise faster auxiliary model that proposes candidate tokens. The main model verifies those candidates. Accepted candidates can reduce the number of sequential generation steps required by the main model.

```dockerfile
FROM ./main-model.gguf
DRAFT ./draft-model.gguf
PARAMETER draft_num_predict 4
```

`DRAFT` and `draft_num_predict` serve different purposes:

- `DRAFT` identifies the draft model's weight files.
- `draft_num_predict` sets the maximum number of draft tokens proposed at each speculative step.

The draft model must be compatible with the target model and the runtime's speculative-decoding requirements. In the current implementation, draft weights are supplied as local files; remote base-model references do not support attached draft files.

> **Note:** Models with embedded Multi-Token Prediction (MTP) tensors may use speculative decoding without a separate `DRAFT` file. Consult the current parameter reference for the behavior of `draft_num_predict` and the model architecture being used.

---