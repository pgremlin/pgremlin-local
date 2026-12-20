# pgremlin Local

Local inference engine for pgremlin: it picks a model and quantisation that fits your
machine, starts llama.cpp's `llama-server` sized for it, schedules your agents' calls, and
checks that a speed setting leaves the answers unchanged before it is trusted.

This repository holds the downloads and the release notes for each version. The source is
not published here.

- Product: https://pgremlin.com
- Releases: see the Releases tab. The first downloadable build is being packaged; until it
  is listed there, nothing here installs.

Status: early. Measured on one Apple Silicon Mac; other platforms are untested.
