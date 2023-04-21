# Welcome to the llmsearch wiki!

As people find llmsearch useful, I will expand this.
Let me know what you would like to see.

The openai plugin format is a pretty standard web endpoint, as defined in the openapi.yaml

(the yaml also includes what looks like a bunch of text comments, which chatGPT reads to understand capabilities of the plugin.)

This means, if you run main.py, quart_cors will start a simple webserver hosting the endpoints defined in the yaml. Since llmsearch currently has authentication off, this means anything can use the endpoints, not just openai.