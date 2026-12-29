![BlogSquare landing page](docs/images/banner.png)

# BlogSquare

The website design for a blogging platform with AI writing help. This is an early version: the landing page, contact
page and themes are built. Sign-in, writing posts and the AI features are not.

## Screens

| Light | Dark |
| --- | --- |
| <img src="docs/images/light.png" width="420" alt="Landing page in the light theme"> | <img src="docs/images/dark.png" width="420" alt="Landing page in the dark theme"> |

## What works today

| Part | State |
| --- | --- |
| Landing page with a rotating card stack and topics | Built |
| Separate phone layout | Built |
| Light and dark themes | Built |
| Contact page with a rotating globe, form and questions | Built, but the form does not send anything yet |
| About and Login pages | Title and one line only |
| Accounts, posts and AI writing help | Not started |

## Run it

You need Node.js 20 or newer.

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
npm start
npm run lint
```

On Windows, `run.bat` installs, starts the site and opens the browser. `build.bat` does the same with a production build.

## Built with

Next.js 15 (App Router), React 19, TypeScript and Tailwind CSS 4, with react-globe.gl for the globe.

## Folders

```
src/app/         pages, layout and global styles
src/components/  landing page, navigation and theme switch
```
