# be-randommovie (build)

Build di produzione del BE di [RandomMovie.it](https://www.randommovie.it), deployata su Render.

Contiene solo il bundle generato da esbuild (`server.js`, senza dipendenze esterne) e il template del prompt AI (`src/ai/prompt.md`). Il sorgente è in un repository privato: **non modificare questi file a mano**, si rigenerano dalla root del progetto con `npm run be:release`.

Nessun segreto è incluso: le variabili d'ambiente (`CORS_ORIGIN`, `IP_API_URL`, `TMDB_ACCESS_TOKEN`, `OPENAI_API_KEY`, `AI_PROMPT_TEMPLATE_PATH`, `DEBUG`, `AXIOS_DEBUG`) si impostano nel pannello di Render.

## Render

- Build Command: `npm install`
- Start Command: `NODE_ENV=prod node server.js`
