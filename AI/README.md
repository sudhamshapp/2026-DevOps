How to run claude code on local models for absolutely zero cost
basically install the claude code then we will learn how to integrate with ollama which serving the models locally(models are running locally on the machine we don't Anthropic API keys and no need of paying API  usage)

download the ollama(ollama --version, ls) ------> then choose the model
models(gpt-oss:20b, quen coder3, glm-4.7-flash)

ollama download for linux on ubnutu - curl -fsSL https://ollama.com/install.sh | sh
pull the model - ollama pull gpt-oss:20b(this the model name)
then people think the claude code and open claw not good with the local models(export OLLAMA_CONTEXT_LENGTH=32000)

install claude(curl -fsSL https://claude.ai/install.sh | bash) and then you've to invoke the local model which  we installed in the above step(gpt-oss:20b) using claude and ollama(ollama launch claude --model  gpt-oss:20b)
and all you need to do is fire the questions

ollama allows you to run open source models on an instance which means we're going to run LLMs on an instance


