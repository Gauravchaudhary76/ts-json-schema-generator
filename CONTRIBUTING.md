# Contributing

All changes are based off the default `next` branch. Install the dependencies with `npm ci`.

Coding agents read [AGENTS.md](AGENTS.md), which has the layout of the code, the conventions for tests and pull requests, and the guide for benchmarks and slowdowns.

## Run locally

`npm run --silent run -- --path 'test/valid-data/type-mapped-array/*.ts' --type 'MyObject'`

The script builds the project and runs the compiled command line.

## Debug

`npm run --silent debug -- --path 'test/valid-data/type-mapped-array/*.ts' --type 'MyObject'`

And connect via the debugger protocol.

[AST Explorer](https://astexplorer.net/) is amazing for developers of this tool!

## Test

- `npm test` runs all tests, `npm run test:fast` skips the type checks.
- `npm run lint` checks the code and `npm run format` fixes what it can.
- `npm run test:update` rewrites the expected schemas of the tests. See [test/README.md](test/README.md) for adding a test case.

## Benchmark

[CodSpeed](https://codspeed.io) measures every pull request against `next` and comments on the pull request when a benchmark gets slower or faster. The benchmarks are the vega-lite schema and one per folder in `test/valid-data`.

`npm run bench` builds the checkout and compares it with the version published under the npm dist-tag `next`. `npm run bench -- latest` compares it with version 2. The command prints a Markdown report with tables and Mermaid charts, and writes it to a new folder in `bench/results`.

What each of the two measures, how to read their results and how to investigate a slowdown are in [AGENTS.md](AGENTS.md#benchmark).

## Command line

The code of the command line is in `src/Cli`. Its options are defined in `src/Cli/options.ts`, and the help is generated from them.

The options in the README, between `<!-- usage -->` and `<!-- usagestop -->`, are the output of `--help`. A test fails when they differ, and `npm run test:update` rewrites them.

## Publish

Publishing is handled by a 2-branch [pre-release process](https://intuit.github.io/auto/docs/generated/shipit#next-branch-default), configured in `publish-auto.yml`. All changes should be based off the default `next` branch, and are published automatically.

- PRs made into the default branch are auto-deployed to the `next` pre-release tag on NPM. The result can be installed with `npm install ts-json-schema-generator@next`
    - When merging into `next`, please use the `squash and merge` strategy.
- To release a new stable version, open a PR from `next` into `stable` using this [compare link](https://github.com/vega/ts-json-schema-generator/compare/stable...next).
    - When merging from `next` into `stable`, please use the `create a merge commit` strategy.
