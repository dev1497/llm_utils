# Token counting for LLMs.
- For direct Open AI API integration, use tiktoken library for Python. 
- For direct count , use online tokenizer: https://platform.openai.com/tokenizer
- Through langchain, you can use small piece of code snippet like this:
```
from langchain.chat_models import init_chat_model

llm = init_chat_model(model="gpt-4o-mini")
openai_response = llm.invoke("hello")
openai_response.usage_metadata
```


# Reference docs: 

https://github.com/openai/tiktoken?tab=readme-ov-file
https://github.com/openai/openai-cookbook/blob/main/examples/How_to_count_tokens_with_tiktoken.ipynb
https://python.langchain.com/docs/how_to/chat_token_usage_tracking/
