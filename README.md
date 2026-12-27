# Currency conversion exercise

Convert sample amounts between currencies in a terminal.

[![CI](https://github.com/Sohail-AI-Architect/cli_currency_conveter/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/cli_currency_conveter/actions/workflows/ci.yml) ![TypeScript](https://img.shields.io/badge/TypeScript-155e75?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-374151?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-166534)

[Check runs](https://github.com/Sohail-AI-Architect/cli_currency_conveter/actions) · [Report an issue](https://github.com/Sohail-AI-Architect/cli_currency_conveter/issues)

## How it works

The prompt selects a source, destination and amount. A table of fixed example rates determines the result.

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Sohail-AI-Architect/cli_currency_conveter.git
cd cli_currency_conveter
npm ci --ignore-scripts
node index.js
~~~

The rates are illustrative. They do not refresh from a market feed.

No environment keys are required for this example.

## Verify changes

~~~sh
npm ci --ignore-scripts
node --check index.js
~~~

## Attribution

The package credits Syeda Shanzay as the author.
