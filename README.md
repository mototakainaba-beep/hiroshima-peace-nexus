# The Hiroshima Peace Nexus Website

Static event announcement website for The Hiroshima Peace Nexus inaugural networking meeting.

## Run locally

Use Node.js 22.12 or later.

```bash
npm install
npm run dev
```

Build the production site:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Update the agenda

Edit `content/agenda.yml`. Keep the public program clear and omit internal logistics. Use `To be confirmed` for uncertain times, speakers, or session details.

Example request:

> Please update the Day 2 agenda to add a session titled Building the Next Nexus from 10:00 to 12:30. Use To be confirmed for speakers.

## Add a speaker or participant

Edit `content/speakers.yml`.

```yaml
- name: "Example Name"
  role: "Emergency Response Specialist"
  affiliation: "Example Organization"
  country: "Japan"
  bio: "Short public-facing bio."
  image: "/images/speakers/example-name.jpg"
  public: true
```

Set `public: false` for entries that should not appear on the website.

Example request:

> Please add Dr. X to the speakers section using the photo public/images/speakers/dr-x.jpg. Update content/speakers.yml only and run the build.

## Add a face photo

Place the image in `public/images/speakers/`, then set the `image` field in `content/speakers.yml`.

If no image is set, the site displays a clean placeholder avatar.

## Add an organization logo

Place the logo in `public/images/logos/`, then update `content/partners.yml`.

```yaml
- name: "Peace Winds Japan"
  logo: "/images/logos/peace-winds-japan.png"
  url: ""
  category: "Organizer"
  public: true
```

If no logo is set, the site displays the organization name as text.

## Deploy to GitHub Pages

The repository includes `.github/workflows/deploy.yml`.

Required repository setting:

1. Open GitHub repository settings.
2. Go to **Pages**.
3. Set **Build and deployment** source to **GitHub Actions**.
4. Push to the `main` branch or run the workflow manually.

For project pages, the Astro base path is set automatically from `GITHUB_REPOSITORY` during GitHub Actions. If the site needs a custom base path, set `PUBLIC_BASE_PATH` in the workflow environment.

## Never publish

Do not publish flight information, passport information, visa information, ticketing status, accommodation or hotel arrangements, reimbursement or budget information, internal invitation status, private planning comments, or internal operational notes.

When uncertain, omit the detail or write `To be confirmed`.
