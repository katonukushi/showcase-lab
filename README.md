# showcase-lab

Public showcase for experiments that have outgrown the prototype stage.

## How it deploys

- Connected to Cloudflare Workers (Workers & Pages → Import a repository).
- Push to `main` → live at `showcase-lab.<subdomain>.workers.dev` (public).
- Push any other branch → its own preview URL: `<branch>-showcase-lab.<subdomain>.workers.dev`.

## Structure

```
public/            static files served as-is
  index.html       landing page listing the experiments
  <experiment>/    one folder per experiment (index.html inside)
wrangler.jsonc     Cloudflare config
```

## Adding an experiment

1. Create `public/<name>/index.html`.
2. Link it from `public/index.html`.
3. Push. Done.
