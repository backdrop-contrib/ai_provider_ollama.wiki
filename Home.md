## AI Provider Ollama

Connect Backdrop’s AI features to an Ollama server you run. A locally installed model can process requests on your own hardware. Use it for chat, text generation, and search embeddings. Some models also support image input, tool calling, or typed decisions.

## Set up

1. Install and enable the provider module. Backdrop CMS 1.x, PHP 8.2 or later, and the AI module. A reachable Ollama server with at least one installed model is required.
2. Open **AI settings** at `admin/config/ai/settings`, enable the provider, and save.
3. Set **Ollama Server URL** to an address Backdrop can reach. The default is `http://localhost:11434`. Local Ollama requires no API key.

## Try it

Run `ollama pull llama3.2` on the Ollama server, refresh the model list in Backdrop, and try the model in a chat feature. Use **Default models** at `admin/config/ai/settings/defaults` when the feature uses site-wide choices.

## Model capabilities

The provider lists models through `/v1/models`, then reads each model's native
`/api/show` capabilities to filter selectors: `completion` for chat/text,
`embedding` for embeddings, `vision` for vision, and `tools` for tool calling.
Model names are not used to guess capabilities. The base URL may include `/v1`.
Capability lookups also recognize `thinking`, `insert` (fill-in-the-middle), and
`audio` metadata. Vision, tool calling, thinking, and insertion additionally
require `completion`. Audio metadata does not imply dedicated TTS/STT endpoint
support. Native metadata does not enable currently unimplemented image, speech,
or moderation methods in this adapter.

Models with the `decision` capability (Ollama 0.35 or later) are listed as
decision models, and `decide()` sends them to Ollama's `/v1/systemone`
endpoint for typed answers with calibrated probabilities. Other models answer
decisions through the AI module's tool-calling or JSON emulation.

Metadata is cached for six hours; failed or missing metadata is cached for five
minutes. The AI settings model-cache refresh clears this metadata too. Discovery
does not run inference. Servers or proxies must expose `/api/show` for automatic
classification. Models without metadata remain in the full catalog but are
excluded from capability-specific selectors. Existing manual overrides at
`admin/config/ai/settings/capabilities/ollama` and capability alter hooks still
apply. Unsupported image, speech, and moderation operations have no automatic
model selections.

## Running Ollama

Install and start Ollama on a server Backdrop can reach. In Docker, use the Ollama service name in the server URL, for example `http://ollama:11434`. Keep pulled models on a persistent volume if you run Ollama in a container. Use the library to find a model that fits your hardware and operation. [Ollama documentation](https://docs.ollama.com/) · [Model library](https://ollama.com/library)

## Search embeddings

The provider exposes a model quirk for `nomic-embed-text`. Consumers such as AI Search can look it up to apply `search_query: ` to searches and `search_document: ` to indexed text.

## Troubleshooting

- If the site reports a connection error, run `curl http://localhost:11434/api/tags` from the Backdrop runtime using the configured host and port. In containers, use the Ollama service address if Ollama runs in a separate container.
- If the catalog is empty, run `ollama list` on the server to see which models are installed.
- If a model is in the catalog but absent from an operation selector, verify that the proxy forwards `/api/show`, refresh the model cache, and review **Model capabilities**.
- If requests run slowly or exhaust memory, try a smaller model and reduce concurrent requests.

When reporting a problem, include the module version, operation, model ID, and error message. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_provider_ollama/issues)
