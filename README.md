# @poma-ai/n8n-nodes-primecut

An [n8n](https://n8n.io) community node for [PrimeCut](https://poma-ai.com) by POMA AI. PrimeCut converts documents (PDF, Office files, images, spreadsheets and more) into **chunks** and **chunksets**: structure-aware pieces of text ready for embeddings and vector stores. Use it in place of n8n's default text splitter when you run your own vector store and retrieval.

The step-by-step guide lives in the POMA AI docs: [PrimeCut for n8n](https://www.poma-ai.com/docs/integrations/n8n).

## Installation

Follow the [installation guide](https://docs.n8n.io/integrations/community-nodes/installation/) in the n8n docs. The package name is `@poma-ai/n8n-nodes-primecut`.

## Credentials

Create an API key at [console.poma-ai.com](https://console.poma-ai.com), then add a **PrimeCut API** credential in n8n:

| Key kind | API Key | Project ID |
|----------|---------|------------|
| Project key (`poma_proj_…`), bound to one project | the key | leave empty |
| Account key, can address any of your projects | the key | the project to use, or empty for the account's default PrimeCut project |

The node sends the key as a Bearer token and, when Project ID is set, an `X-Project-ID` header. The credential test lists the caller's active jobs (`GET /activeJobs`). What it tells you:

- An unknown or expired key: "The API key was rejected".
- A key for another POMA product (index4.ai): "Refused: the key is for another POMA product".
- The test checks the key only. A Project ID that is not a UUID is rejected by the node before any request ("'Project ID' in the credential is not a UUID"). A well-formed but wrong Project ID passes the test and shows up on the first Chunk instead: with a project key, "The 'Project ID' in the credential does not match the project key's project"; with an account key, "'Project ID' in the credential is not a project this key can use".

## Operations

| Resource | Operation | What it does |
|----------|-----------|--------------|
| Document | Chunk | Upload a file (binary field) or a URL. PrimeCut converts and chunks it. By default the node waits for the job and returns one item per chunkset (or per chunk). With waiting off it returns the `jobId` right away. |
| Job | Get Status | State of a chunking job started with waiting off. |
| Job | Get Results | The chunksets or chunks of a finished job, same output settings as Chunk, including **Include Metadata** under Options. |

### Output

With **Simplify** on (the default) and **Return** set to Chunksets, each item looks like:

```json
{
  "text": "Sample Document Overview\nDummy PDF file\n[IMAGE:Dummy PDF file]",
  "jobId": "6fc01271-…",
  "fileName": "report.pdf",
  "chunksetIndex": 0,
  "firstChunk": 0,
  "lastChunk": 2,
  "page": 1,
  "heading": "Dummy PDF file",
  "canonicalUrl": "https://example.com/report.pdf",
  "embedText": "…"
}
```

`page` is the page of the first chunk on the chunkset's path that has one (a document-level chunk reports page 0). The path starts at the top of the document, so for a passage deep inside a long section this is the page where the section starts, not the page of the passage itself; set Return to Chunks for the exact page of every piece. `heading` is the text of the chunk directly above the chunkset's leaf chunk: the section title in a cleanly structured document, sometimes a sentence in a PDF whose structure nests paragraphs (the document title for a set directly under the root). A chunkset is a root-to-leaf path through the document, so `firstChunk` is usually 0 and `lastChunk` identifies the set. `embedText` is PrimeCut's embedding variant of the text (usually the same words with whitespace normalised); embed `text` unless you want it. Image and table placeholders such as `[IMAGE:Dummy PDF file]` stay inline in `text`.

With Return set to Chunks each item carries `text`, `chunkIndex`, `parentChunkIndex`, `depth`, `page`, `lang`, plus the same `jobId`, `fileName`, `canonicalUrl` and `embedText` fields as above. `embedText` only appears when it differs from `text`. With Simplify off the raw chunkset or chunk objects are returned. A document that yields no chunks produces no items, so a downstream node simply does not run.

**Include Metadata**, under Options on both Chunk and Get Results, adds `documentMetadata` to every item: the details PrimeCut stored with the document (`source_file`, `source_type`, `file_id`, `version`, `creation_date`, `chunk_page_numbering` and the labels as `meta_tags`). Simplified items also get `labels`, the document's labels as an array, ready to map into a vector store payload for filtering. It is off by default, and without it the output is exactly as shown above.

### Feeding a vector store

n8n's Default Data Loader re-splits text at 1000 characters by default and ignores incoming fields, which would undo PrimeCut's work. Wire it like this (the `examples/chunk-file-to-qdrant.json` workflow does):

- Default Data Loader: Type of Data **JSON**, Mode **Load Specific Data**, Data `{{ $json.text }}`, Text Splitting **Custom**
- Character Text Splitter under it with a chunk size larger than any chunkset, for example 100000, so nothing is re-split
- Metadata on the loader: `fileName`, `chunksetIndex`, `canonicalUrl` mapped from `{{ $json.<field> }}`, plus `labels` when Include Metadata is on. `page` and `heading` map the same way; see Output above for what they hold

With these settings Qdrant stores one point per chunkset, the whole chunkset text as `content` and the mapped fields in the payload. For a local Qdrant, `docker compose up` in this package starts one next to n8n (credential URL `http://qdrant:6333`, no API key, dashboard at http://127.0.0.1:6333/dashboard). The example uses Google Gemini for the embeddings and for the chat model, so one Google AI Studio key covers both. Any embeddings node and chat model work in their place, for example Embeddings Ollama with `bge-m3` for embeddings that stay on your machine. Qdrant sizes a collection's vectors on the first insert, so use a new collection name when you change the embeddings model.

The second half of the example is the retrieval side: a Chat Trigger and an AI Agent with a second Qdrant Vector Store node attached as a tool (Operation Mode **Retrieve Documents (As Tool for AI Agent)**) on the same collection, with the same embeddings model. A chunkset begins with its document title and the headings above the passage, so the agent can name the section each point comes from. The system prompt limits the agent to two searches and tells it to say when the documents do not cover the question; Max Iterations 4 is the backstop against a loop.

### Chunk behaviour

- Input items are all submitted first, then the node waits for the jobs together under one deadline (**Timeout (Seconds)**, default 600, taken from the first Chunk item).
- When the account is at its concurrent job limit the API answers `429`; the node waits the suggested `Retry-After` and retries within the deadline. Demo accounts allow one job at a time.
- A job is finished when it is `done` and its result is stored; `failed` and `blocked` are final. A job still running at the deadline fails with its job ID in the message so it can be fetched later with **Job > Get Results**. With "Continue on fail" the item carries `{ error, jobId, status: "timeout" }`.
- Results too large to return inline (the API reports `skipped_members`) raise an error pointing at the archive download instead of returning a partial set.

## Using the node as an AI Agent tool

The node declares `usableAsTool`. The operations that make sense for an agent are Chunk from a URL and the Job operations; Chunk from a binary field needs a file an agent cannot supply.

## Compatibility

Tested on n8n 2.44 (the `n8nio/n8n` image). Built against n8n-workflow 2.44 on Node 22, with no runtime dependencies.

## Development

```bash
fnm use            # Node 22, from .node-version
npm install
npm run lint
npm run build
npm run dev        # the n8n-node CLI starts n8n with this node loaded, http://localhost:5678
```

`docker compose up` starts a plain n8n container with the built `dist/` mounted as a custom extension, plus a Qdrant container for the vector store example.

## Example workflows

Importable workflows live in [`examples/`](examples). In n8n, choose **Import from File** from the workflow menu, pick the JSON file, then add your credential to the PrimeCut node.

| File | What it shows |
|------|---------------|
| [`chunk-url.json`](examples/chunk-url.json) | Chunk a 15-page paper by URL, wait, get one item per chunkset |
| [`chunk-file-to-qdrant.json`](examples/chunk-file-to-qdrant.json) | End to end: download a file, chunk it from the binary field, insert the chunksets into Qdrant with the loader settings above, then ask a chat agent that searches the collection. Needs PrimeCut, Qdrant and Google Gemini credentials |

## Release

A version tag triggers `.github/workflows/publish.yml`, which checks that the tag matches `package.json`, lints, builds and publishes the package to npm with a provenance statement through npm trusted publishing. To release: set the version in `package.json`, date the entry in `CHANGELOG.md`, commit, then `git tag <version> && git push origin main <version>`.

## Resources

- [PrimeCut](https://poma-ai.com)
- [PrimeCut for n8n guide](https://www.poma-ai.com/docs/integrations/n8n)
- [POMA API reference](https://api.poma-ai.com/docs)
- [n8n community nodes documentation](https://docs.n8n.io/integrations/community-nodes/)

## License

MIT
