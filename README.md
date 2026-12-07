# tedock n8n templates

Two free n8n workflows you can import and run. They use my Apify tools to do the heavy lifting.

| Template | What it does |
|---|---|
| `1-docs-to-knowledge-base-chat.json` | Turns documents (PDF, Word, PowerPoint) into clean Markdown chunks with page numbers, stores them in Supabase, then lets you chat with them and get answers that cite the file and page. |
| `2-podcast-to-summary-email.json` | Watches a podcast feed, transcribes each new episode, and emails you a short summary with key points, timestamps and subtitle links. |

## How to use

1. In n8n choose **Import from file** and pick a `.json` file.
2. Install the Apify node and add your own Apify API token as a credential. Template 1 also needs OpenAI and Supabase credentials; template 2 needs OpenAI and Gmail. No keys are included, and each workflow has a setup note on the canvas.
3. Run it.

## Cost

Running them uses the Apify tools, priced per use on the Store. Each Apify node has a "Max cost per run" cap set to $1.

## The tools behind them

- [PDF, Word & PowerPoint to Markdown](https://apify.com/tedock/doc-to-markdown) ([showcase repo](https://github.com/Tiioc/apify-doc-to-markdown))
- [Audio & Video Transcriber](https://apify.com/tedock/transcribe-audio) ([showcase repo](https://github.com/Tiioc/apify-transcribe-audio))

*Built by directing AI (Claude); I design, test and run it.*
