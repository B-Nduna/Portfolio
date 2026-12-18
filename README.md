# Bongani Nduna — Portfolio

Personal portfolio built with React and Vite. It includes selected projects, notes, and contact information.

## Development

```sh
npm install
npm run dev
```

## Build and preview

```sh
npm run build
npm run preview
```

## GitHub Pages and custom domain

The site is deployed to GitHub Pages by the workflow in `.github/workflows/deploy.yml`.
The production build uses the origin root and includes `public/CNAME` for
`bnduna.codevenient.co.za`.

Configure the domain's DNS with a CNAME record:

| Type | Host | Value |
| --- | --- | --- |
| CNAME | `bnduna` | `b-nduna.github.io` |

In the repository's **Settings → Pages**, select **GitHub Actions** as the build
and deployment source. After DNS has propagated and Pages verifies the domain,
enable **Enforce HTTPS**.
