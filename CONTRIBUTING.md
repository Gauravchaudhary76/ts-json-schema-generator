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

`npm run bench` builds the checkout and compares it with the version published under the npm dist-tag `next`. `npm run bench -- latest` compares it with version 2. The command prints a Markdown report with tables and Mermaid charts, and writes it to a new folder in `bench/results`.

The options, how to read the report and how to investigate a slowdown are in [AGENTS.md](AGENTS.md#benchmark).

### CodSpeed

The CodSpeed workflow runs `bench/runner.mjs` under [CodSpeed](https://codspeed.io) on pull requests and on pushes to `next`. It measures one benchmark for `vega-lite` and one for each folder in `test/valid-data`, named `fixtures/<folder>`, split over five jobs. Each benchmark runs the generator once on a fresh program, after one unmeasured run, and CodSpeed simulates the CPU cost of that run.

- The program is created outside the measurement. The measurement covers `createGenerator` and `createSchema`, which includes the JavaScript side of the `typescript` client.
- The compiler process of TypeScript 7 is neither traced nor measured, and the time spent waiting for it is a system call, which CodSpeed does not count. More compiler requests show up only as more work in the client.
- CodSpeed compares a pull request with the latest commit of the base branch that has a CodSpeed run, so the comparison starts once the workflow has run on `next`.

To investigate a regression, open the link in the CodSpeed comment on the pull request and compare the flame graphs of the benchmark. Agents can use the [CodSpeed MCP server](https://codspeed.io/docs/ai/mcp), for example `compare_runs` and `query_flamegraph`. `npm run bench` then shows whether the request counts changed.

## Command line

The code of the command line is in `src/Cli`. Its options are defined in `src/Cli/options.ts`, and the help is generated from them.

The options in the README, between `<!-- usage -->` and `<!-- usagestop -->`, are the output of `--help`. A test fails when they differ, and `npm run test:update` rewrites them.

## Publish

Publishing is handled by a 2-branch [pre-release process](https://intuit.github.io/auto/docs/generated/shipit#next-branch-default), configured in `publish-auto.yml`. All changes should be based off the default `next` branch, and are published automatically.

- PRs made into the default branch are auto-deployed to the `next` pre-release tag on NPM. The result can be installed with `npm install ts-json-schema-generator@next`
    - When merging into `next`, please use the `squash and merge` strategy.
- To release a new stable version, open a PR from `next` into `stable` using this [compare link](https://github.com/vega/ts-json-schema-generator/compare/stable...next).
    - When merging from `next` into `stable`, please use the `create a merge commit` strategy.
