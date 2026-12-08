# Marginalia (GitHub Pages + Groq)

An AI annotator for close reading, running entirely in the browser and powered by [Groq](https://groq.com/). Paste a passage and get short margin notes. Each note picks an exact quote from your text and links a **concrete** detail to the **abstract** idea it points to, tagged **Character + Plot**, **Authorial Choice**, or **Theme**. You also get a short end note.

There is no server. Each visitor pastes their own free Groq API key, and the page calls Groq directly from their browser.

## Publish on GitHub Pages

1. Create a new GitHub repo and push these files to it (they should sit at the repo root).
2. In the repo, go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. After a minute, your site is live at `https://<your-username>.github.io/<repo-name>/`. Share that link.

## Getting a key

Sign up at [console.groq.com](https://console.groq.com/keys) and create an API key (it starts with `gsk_`). Groq has a free tier that needs no credit card. It is limited by requests and tokens per minute and per day, and the limits differ by model. Your exact numbers are on the Limits page in the Groq console.

If you hit a rate limit, wait a minute or paste a shorter passage. Input is capped at 8,000 characters.

## Important: keys

- **Never put your own API key in this code.** Everything in a GitHub Pages site is public, so anyone could read it and use your quota.
- Visitors enter their own key. It is sent only to `api.groq.com`. If they tick "Remember my key", it is saved in that browser's local storage. Tell them not to tick it on shared computers.
- Want students to use it without keys of their own? Host the server version instead (Render has a free tier).

## Changing the model

The model box defaults to `openai/gpt-oss-120b`. If you want something faster and lighter on your rate limits, try `openai/gpt-oss-20b`. Once a key is entered, the box suggests the models available to that key.

Groq changes its model list over time. Some models, such as `llama-3.3-70b-versatile`, are now listed as enterprise-only and give a "does not exist or you do not have access" error on a normal account. If you see that error, pick another model from the list or check [console.groq.com/docs/models](https://console.groq.com/docs/models).

## Files

| File | What it does |
| --- | --- |
| `index.html` | The page |
| `style.css` | Styles |
| `app.js` | Calls Groq, matches quotes to your text, draws the notes |
| `prompt.js` | The annotation guidelines. Edit this to change the style, length, or categories |

You can also open `index.html` directly in a browser to try it locally.

## License

MIT
