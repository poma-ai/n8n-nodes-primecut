# Changelog

## 0.1.3 (unreleased)

- Documentation links point to the POMA AI docs instead of the GitHub README: the docs link in the credential dialog opens the credential section of [PrimeCut for n8n](https://www.poma-ai.com/docs/integrations/n8n#add-the-credential), and the node's documentation link opens the page itself. The README links to the page too.
- Example `chunk-file-to-qdrant.json` is now an end-to-end workflow: it ingests a 15-page paper (arXiv 1706.03762v7) into Qdrant, one point per chunkset, and adds a Chat Trigger with an AI Agent that searches the collection through a Qdrant tool. Embeddings and chat model are Google Gemini in place of OpenAI embeddings, the collection is `primecut-chunksets`, and the agent is limited to two searches with Max Iterations 4.
- Example `chunk-url.json` chunks the same paper in place of a one-page test PDF, so the output shows chunksets across sections and pages.
- The Qdrant example maps `fileName`, `chunksetIndex` and `canonicalUrl` into the payload and no longer `page` and `heading`.
- README: `page` and `heading` of simplified chunksets are described as the node computes them. `page` is the page where the chunkset's path first has one, in practice the start of its section, and `heading` is the text of the chunk above the leaf.
- No change to what the node does.

## 0.1.2 (2026-10-29)

- Node and credential icon is the POMA mark instead of a generic document drawing.

## 0.1.1 (2026-10-29)

- Published through npm trusted publishing (GitHub Actions OIDC) instead of an access token. No functional changes.

## 0.1.0 (2026-10-29)

- PrimeCut node: Document (Chunk from a file or URL, wait for the job, return chunksets or chunks), Job (Get Status, Get Results).
- PrimeCut API credential accepting project API keys and account API keys (optional Project ID), with a credential test.
- Include Metadata option on Chunk and Get Results: adds `documentMetadata` to every item and a `labels` array to simplified items.
