# Portfolio – how to customise and publish

## 1. Customise
Open `index.html` and edit the `PROFILE` object near the top of the `<script>`. Everything (the page AND the chat assistant's knowledge) comes from it. Replace every `[bracketed]` placeholder: company, metrics, email, LinkedIn, GitHub, certifications, education, notice period.

Replace `Bhavana_Krishnan_Resume.pdf` with your real resume (keep the file name).

## 2. Publish free (pick one)
- **GitHub Pages**: push this folder to a repo → Settings → Pages → deploy from `main`. URL: `https://<user>.github.io/<repo>`.
- **Netlify**: drag-and-drop this folder at app.netlify.com/drop.
- **Azure Static Web Apps**: since you know Azure — deploy via the VS Code extension or Azure DevOps pipeline.

## 3. Upgrade the chat agent to a real LLM (optional)
The chat works out of the box with in-browser retrieval (RAG-style). To get natural LLM answers:
1. Create a serverless function (Azure Functions / Netlify Function) that receives `{question, context[]}`, calls an LLM with a system prompt like *"Answer as Krishnan's assistant using ONLY the context"*, and returns `{answer}`.
2. Keep your API key on the server, never in `index.html`.
3. Put the function URL in `PROFILE.llmEndpoint`. If it fails, the site falls back to local retrieval.
