# qnap-armel-qts

QTS with Alpine Linux (musl) in place of its base system, for QNAP models with
an ARMv5 CPU (Marvell Kirkwood). It is not a QNAP product, and QNAP has nothing to do with it.
The architectures are named as Alpine names them.

This is work in progress. There is nothing to install yet.

What all architectures share (the patches for musl and gcompat, the scripts that
put the image together, the tests) is in
[qts-alpine-ci](https://github.com/zakinko/qts-alpine-ci). This repository is for
what only these models need.

No file of QNAP, no image and no key is in here. The tests download the official
firmware from QNAP and throw it away after the run.

## Models

| Model | QTS | What the test does |
|---|---|---|
| TS-419P | 4.3.3 | builds the packages and the image, does not start it yet |

Alpine has no packages for this architecture, so they are built from source.

The tests run after a change, and once a week with the newest firmware and the
newest packages of Alpine.

## Licence

BSD, see [LICENSE](LICENSE).
