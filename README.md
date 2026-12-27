# AI proposal generator: API

Laravel API for a tool that turns a client's brief into a proposal a freelancer can edit and send.

A freelancer pastes the brief. The API saves it, hands the writing to a separate AI service, and tells the browser when the proposal is ready.

## How the three parts fit

| Repository | Job |
|---|---|
| **ai-freelance-be** (this one) | Accounts, freelancer profiles, proposals, PDF export |
| [ai-freelance-ai](https://github.com/ramdanisyaputra/ai-freelance-ai) | Reads the brief, works out scope and estimate, writes the proposal |
| [ai-freelance-fe](https://github.com/ramdanisyaputra/ai-freelance-fe) | The web app |

Writing a proposal takes a while, so the request does not wait for it. The AI service calls the API back when it is done, using its own token, and Laravel Reverb pushes the result to the browser.

## Built with

PHP 8.2, Laravel 12, Sanctum, Reverb, DomPDF

## Run it locally

```bash
composer run setup
composer run dev
php artisan reverb:start
```

`composer run setup` installs everything, creates `.env` and prepares the database. Set `AI_SERVICE_URL` and `AI_SERVICE_TOKEN` in `.env` so the API can reach the AI service.

## Main endpoints

| Method | Path | What it does |
|---|---|---|
| POST | `/api/register`, `/api/login` | Create an account, sign in |
| POST | `/api/generate-proposal` | Start a new proposal |
| GET | `/api/proposals` | List your proposals |
| PUT | `/api/proposals/{id}` | Save your edits |
| GET | `/api/proposals/{id}/pdf` | Download as PDF |
| POST | `/api/ai/callback/proposal/{id}` | Used by the AI service only |
