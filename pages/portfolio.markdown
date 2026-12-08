---
layout: default
title: Portfolio
permalink: /portfolio/
description: "Selected infrastructure and developer tooling projects by Nabin Sademba."
adsense: false
---

# Selected work

I’m Nabin Sademba, a developer based in Fukuoka, Japan. These projects show my work on cloud infrastructure and developer tooling.

## Moving audio processing to AWS Lambda

I moved audio combining and transcription from always-on EC2 workers to Lambda. I used a feature flag to roll out the change and kept the old workers available for rollback. The pipeline went from four always-on instances to one plus on-demand workers, with an estimated 48% reduction in monthly compute costs.

[Read the migration case study]({{ '/blog/2026/07/29/from-four-instances-to-one-lambda-migration.html' | relative_url }})

## TOON FMTR for Visual Studio Code

I built and published a VS Code extension that highlights and formats TOON files and converts between TOON and JSON. It can also convert files on save, with a prompt before overwriting existing output by default.

[Install TOON FMTR](https://marketplace.visualstudio.com/items?itemName=sademban.toon-tools) · [View the source on GitHub](https://github.com/sademban/toon-tools) · [Read the release write-up]({{ '/blog/2026/06/15/publishing-toon-fmtr-vscode-extension.html' | relative_url }})
