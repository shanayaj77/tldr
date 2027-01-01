# llm chat

> Hold an ongoing chat with a model.
> More information: <https://llm.datasette.io/en/stable/help.html#llm-chat-help>.

- Start an interactive chat:

`llm chat`

- Start a chat with a specific model:

`llm chat {{[-m|--model]}} {{gpt-5.5}}`

- Start a chat with a system prompt:

`llm chat {{[-s|--system]}} "{{You are a helpful assistant}}"`

- Continue the most recent conversation:

`llm chat {{[-c|--continue]}}`

- Continue a specific conversation:

`llm chat {{[--cid|--conversation]}} {{conversation_id}}`

- Start a chat using a saved template:

`llm chat {{[-t|--template]}} {{template_name}}`

- Show token usage after each chat turn:

`llm chat {{[-u|--usage]}}`
