Vagabond WhatsApp Bot
Sends a garment photo via WhatsApp and receives the official brand spec in reply — composition, colour, construction, care instructions, and a search link to the product. Replaces Vaughan's manual workflow of uploading photos to Gemini chat.

How to use the bot

Open WhatsApp and send a clear photo of a garment to the bot number
Wait 20–30 seconds — the bot is searching the web
You will receive one of three replies:

- Identified — the bot found the product with high confidence. Full spec included.
- Low confidence — the bot found a probable match but isn't fully certain. Verify before using for production.
- Unidentified — the bot could not find a matching product. It will show you what it can see in the photo (garment type, colours, visible features).

Tips:
- Send one garment per photo
- Make sure the brand label or hangtag is visible if possible
- The search link in the reply opens a Google search for the exact product — tap it to find the product page directly


Credentials
All credentials are stored in n8n's encrypted Credentials store. No values are stored in this repo, in Notion, or anywhere else.

Credential name: Gemini API , What it's for: KeyAuthenticates calls to the Gemini 2.5 Pro API
Credential name: Twilio     , What it's for: Authenticates the Twilio WhatsApp send/receive nodes
Credential name: Telegram Bot,What it's for: Dev testing only — Telegram bot trigger and send

To change any credential: update the value in n8n → Settings → Credentials. The workflow picks it up immediately — no restart needed.

Workflow location
The workflow JSON is stored at:
/workflow/vagabond-whatsapp-bot.json


To import into a fresh n8n instance:

Open n8n → Workflows → Import
Select the JSON file from the repo
Re-enter all credentials in Settings → Credentials
Activate the workflow


How to restart the workflow

- Log in to app.n8n.cloud
- Open the Vagabond WhatsApp Bot workflow
- Toggle Active off → wait 5 seconds → toggle Active on

The webhook URL does not change on restart.

If the workflow stops responding:

Check the Executions tab in the left sidebar for errors
Click the most recent failed execution → click each node to see where it failed
If it's a credential error, rotate the affected key in Settings → Credentials
Toggle Active off and on again

Known limitations

Price: Gemini extracts specs from Google Search snippets. Retail price does not appear in snippets and requires clicking through to the product page — the bot's search link takes you there directly.
Grounding variability: Search results vary between runs. The same photo may return different results on different attempts.