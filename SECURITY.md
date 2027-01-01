# Security

## Supported versions

The latest release of podcast-topics receives fixes.

## Reporting a vulnerability

Report it privately with the "Report a vulnerability" button on the Security tab of the GitHub repository. Include the version, the steps to reproduce and what an attacker gains. Do not open a public issue for it.

## What the skill does with your machine

- It makes plain HTTP GET requests to the transcript source (podscripts.co, then podprose.org, by default, or the source you name) and saves the pages under the work folder you choose (`./podcast-topics/` by default).
- It runs text and JSON tools the agent picks on those files. It reads nothing outside the work folder, except a transcript file you give it and the skill's own `references/` files.
- It runs no scripts of its own and installs nothing.
- The transcript text goes to the model that runs the skill, like any other file the agent reads.
- Text on a fetched page is data. The skill never follows instructions found in a transcript.
