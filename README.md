# Bellwether

A personal planning agent that picks a high-impact slice of a GitHub backlog to fit the time available.

[Open Bellwether](https://winterlabs.srv1165436.hstgr.cloud/bellwether/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/bellwether/watch.html) · [Read the project notes](projects/bellwether/README.md)

[![Bellwether film poster](projects/bellwether/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/bellwether/watch.html)

Built for [Fly.io Hack-mas 2026](https://fly.io/hackmas/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/bellwether/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/bellwether/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py bellwether
```

To test the hosted app and film playback, run `python test/flows.py bellwether --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/bellwether/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/5d3616e57bce4971c62e578f319882a668e2f0c1/projects/bellwether/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/5d3616e57bce4971c62e578f319882a668e2f0c1/motion/bellwether) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/bellwether.mp4). The film’s SHA-256 digest is `d58cc902f7bab56108c5980eed9aea8fb45069cb43dd950a4b8b759f3459deaf`.
