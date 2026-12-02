# ⚠️DO NOT FORGET TO INSTALL OLLAMA! FOLLOW THE INSTRUCTIONS AT THE BOTTOM (LINE 7)⚠️

Just 1 file. A slightly modified version of Gemma3, made to run in Ollama.
### How to install
Literally just download the Modelfile into some folder (NOT DOWNLOADS), open the terminal, run `cd [whatever folder it's in]` then `ollama create DexAIGoldencat`. Boom.

### Install Ollama
To install Ollama (required to run this model), follow the instructions for your OS:
###### Windows
Win + R, type `powershell`, then in powershell run `irm https://ollama.com/install.ps1 | iex`. Now you can install the model!
###### MacOS
Click Spotlight in the menu bar to open Spotlight, type Terminal in the search field, then click Terminal. Now run `curl -fsSL https://ollama.com/install.sh | sh` to install
Requires MacOS 14 or higher
###### Linux
Open your terminal (varies per distro), then run `curl -fsSL https://ollama.com/install.sh | sh` (same as MacOS)



This is an early version, mainly made to experiment on how to build a LLM with Ollama. I run this with a 32GB of RAM mini PC, but you probably don't need that much thanks to the underlying Gemma3:1B being very efficient. I am making this in my spare time, but if you raise an issue, I will happily try and solve it.

duck
