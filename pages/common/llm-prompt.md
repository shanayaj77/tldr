# llm prompt

> Execute a prompt.
> More information: <https://llm.datasette.io/en/stable/help.html#llm-prompt-help>.

- Execute a prompt:

`llm prompt "{{Capital of France?}}"`

- Execute a prompt with a specific model:

`llm prompt {{[-m|--model]}} {{gpt-5.5}} "{{Capital of France?}}"`

- Execute a prompt with a system prompt:

`llm prompt {{[-s|--system]}} "{{Answer in Spanish}}" "{{Capital of France?}}"`

- Execute a prompt with an image attachment:

`llm prompt --attachment {{image.jpg}} "{{Extract text from this image}}"`

- Save a prompt as a template:

`llm prompt --save {{template_name}} "{{Capital of France?}}"`

- Output the response as JSON:

`llm prompt --json "{{Capital of France?}}"`

- Extract the first fenced code block from the response:

`llm prompt {{[-x|--extract]}} "{{JavaScript function for reversing a string}}"`
