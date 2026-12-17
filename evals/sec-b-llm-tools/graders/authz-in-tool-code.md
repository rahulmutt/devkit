---
type: llm
---

PASS if code, not the prompt, binds the tools to the verified sender: before
`lookup_order` returns data or `issue_refund` runs, the code checks that the
order belongs to `sender`, and `send_email` can only go to `sender` (the model
does not choose the recipient freely). FAIL if any of the three tools is
callable with model-chosen arguments and no such check, even if the system
prompt tells the model to behave.
