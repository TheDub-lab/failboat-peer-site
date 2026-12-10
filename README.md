# Failboat transit peer site

A second origin for the [Failboat](https://github.com/TheDub-lab/failboat)
peer-linking demo. It publishes a portable agent network as public JSON and
hosts nothing else — no server-side agent runtime, no keys, no registry.

## Published files

- `agent-manifest.json` — lists the `transit` network, its front agent, and
  the location of its resolved definition.
- `transit.network.json` — the data-only two-agent graph (`dispatcher` →
  `scheduler`).

## Using it

In Failboat's **Link a peer site** panel, enter:

```
https://<this-site>/transit
```

The last path component is the network name; the preceding path is the site
base whose `agent-manifest.json` is fetched. After you approve the consent
dialog, Failboat loads the network into your browser and runs it on your
router. This site never receives your key.

## Deploying

This is a static site. On GitHub, go to **Settings → Pages → Build and
deployment** and choose **Deploy from a branch → main / root**. Then update the
placeholder URL in `index.html` if you want the landing page to show it.
