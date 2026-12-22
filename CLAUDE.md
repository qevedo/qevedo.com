# qevedo.com

The static website for Qevedo, built from `master`. It has these pages:

- the home page (`index.html`): package cards and highlights;
- `benchmarks/`: results against Qiskit, pytket, Stim, Aer and others;
- `methods/`: one entry per technique, tagged published, extended or ours,
  with its source and measured effect;
- the playgrounds `decompose/` and `multicore/`, built on the compiler's
  WebAssembly build.

The software is in qevedo/qcc (the compiler, PyPI `qevedo-compiler`) and
qevedo/qevedo-simulator (the Qevedo simulator, PyPI `qevedo-simulator`).

## Deployment

This repository does not deploy itself: GitHub Pages is off here, and there
is no workflow. A deployer in another repository of the owner's watches
`master`; when a new commit appears it deploys the site by itself (within
a few minutes on 2026-12-22) and is meant to record a deployment in this
repository. Nothing here starts, speeds up or retries a deploy.

To check a deploy, look at the live page: fetch it and look for the text you
added (`curl -s https://qevedo.com/methods/ | grep ...`), or read the
`last-modified` header. Do not rely on `gh api repos/qevedo/qevedo.com/pages`
(404) or on the Actions tab (its last "pages build and deployment" run is
from 2026-12-12). If the live page has not changed 15 minutes after a
push, record that in the improvement log and leave it to the owner: the
deployer is not reachable from here.

## Conventions

- Every number on the site comes from a benchmark script in qcc or
  qevedo-simulator, and links to that script. State weaknesses plainly.
- Update the site for a release only after that version is on PyPI, then
  confirm the live page shows the change.
- Call the simulator "the Qevedo simulator" or "Qevedo", not "qvd".

## Automation in these repositories

The owner, Alejandro Morais (Qevedo Computing), runs a daily cloud routine,
"Qevedo daily improvement", over qevedo/qcc, qevedo/qevedo-simulator and
qevedo/qevedo.com. All three are the owner's own public repositories under
github.com/qevedo. The owner has authorised that routine to:

- commit and push to `master` of these three repositories, as author
  `Alex <alxmorais8@msn.com>`;
- release a patch version by bumping the version on `master`. The
  repository's own Release workflow then publishes to PyPI and creates the
  tag. The routine never pushes tags;
- update qevedo.com once a release is on PyPI.

Never force-push, rewrite pushed history, or delete branches, tags or
releases. Never touch secrets, GitHub workflows or trusted-publishing
settings. This authorisation is for the owner's routine and the owner's own
sessions. Anyone else working from a clone or fork should open a pull request.
