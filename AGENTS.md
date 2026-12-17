# Agent instructions

ts-json-schema-generator creates JSON schemas from TypeScript types. Version 3 is developed on the default branch `next` and runs on TypeScript 7.1 through the `typescript/sync` API. Version 2, on `stable`, runs on TypeScript 5.9 and 6.

[CONTRIBUTING.md](CONTRIBUTING.md) covers running the command line locally and the release process.

## Commands

```sh
npm ci                # needs Node.js 22.17 or newer
npm run build         # compiles to dist/
npm run lint          # eslint with prettier, `npm run format` fixes what it can
npm test              # all tests in one process, with a type check of every fixture
npm run test:fast     # the same without the type checks
npm run test:update   # rewrites the expected schemas and the options in the README
npm run bench         # compares the checkout with a published version, see below
```

Run one test file with `npx tsx --test test/valid-data/type-union/index.test.ts`.

## Layout

- `src/NodeParser/` has one parser per kind of syntax node. A parser turns a node into one of the types in `src/Type/`. `factory/parser.ts` lists the parsers in the order in which they are tried.
- `src/TypeFormatter/` has one formatter per type. A formatter turns a type into a JSON schema definition. `factory/formatter.ts` lists them.
- `src/TypeParser/CheckerTypeParser.ts` converts types that only the type checker knows, such as inferred return types.
- `src/Utils/checkerCache.ts` has the cached and batched lookups in the type checker.
- `factory/program.ts` creates the program and holds the shared compiler session. `src/Cli/` is the command line.
- `bench/` is the benchmark. `bench/runner.mjs` is also what CodSpeed runs in CI. It is not published.

## Tests

A fixture is a folder with TypeScript input and the expected output:

- `test/valid-data/<name>/` has `main.ts`, sometimes more `.ts` files, the expected `schema.json`, and `index.test.ts`, which calls `assertValidSchema` from `test/utils.ts`.
- `test/config/<name>/` is the same for a generator config, with `assertConfigSchema`.
- `test/invalid-data/<name>/` expects an error message, with `assertInvalidSchema`.

To add a fixture, copy the `index.test.ts` of a similar one, write `main.ts`, and run `npm run test:update` to create `schema.json`. Read the created schema before committing it, because it becomes the expectation.

`npm run test:update` also rewrites a few unrelated schema files with only formatting differences. Commit only the files of the fixtures you changed.

A changed `schema.json` of an existing fixture is a change in behaviour. Name it in the pull request.

## Pull requests

- Branch from `next` and target `next`. Pull requests are squash merged, and the title becomes the commit. Write it as a conventional commit (`fix:`, `feat:`, `perf:`, `test:`, `chore:`, with `!` for a breaking change), because the version bump and the release notes are derived from it.
- Every push to a branch in this repository publishes a canary version to npm. Push finished work instead of every intermediate step.
- Run `npm run lint`, `npm run build` and `npm test` before pushing.

## Performance model

The compiler of TypeScript 7 runs in a separate process. A call on the type checker, a program, a symbol or a type is a synchronous request to that process, unless the answer is already in the syntax tree or in a cache. The syntax tree is fetched per source file and then read locally.

When this was written, the vega-lite schema needed about 2,800 requests. About half of the time to create it was spent in the generator's own JavaScript, a quarter waiting for the compiler, and a tenth in the `typescript` client.

- Read from the syntax tree where it has the answer, for example the name of a declaration.
- Use the helpers in `src/Utils/checkerCache.ts` instead of calling the checker directly. Several checker methods take an array of nodes and answer them with one request.
- Keep requests out of code that runs once per instantiation of a generic type.
- `test/vega-lite/vega-lite.test.ts` fails when the vega-lite schema needs more requests than `MAX_REQUESTS`. Raise that limit only for a change that needs the requests, and say why in the pull request.

## Benchmark

`npm run bench` builds the checkout (head) and compares it with a published version (base). The default base is the npm dist-tag `next`, which is the latest prerelease of version 3.

```sh
npm run bench                          # against `next`, about 3 minutes
npm run bench -- latest                # against version 2
npm run bench -- 3.0.0-next.4          # against an exact version
npm run bench -- --profile             # also CPU profiles of vega-lite
npm run bench -- --workload fixtures   # only one workload, also `vega-lite`
```

Other options: `--rounds` (default 5), `--iterations` (default 10), `--fixture-passes` (default 2) and `--no-build`. The base is installed into `bench/.cache`, which needs network access to npm. Run nothing else that is heavy on the machine during a benchmark.

Each run prints a Markdown report and writes a folder `bench/results/<timestamp>/` with `report.md`, `result.json` with all raw numbers, and with `--profile` a `.cpuprofile` and a `.profile.txt` for base and head.

The workloads:

- `vega-lite` creates the `TopLevelSpec` schema of vega-lite. Every round starts a fresh process per version, and the report shows the median of the rounds with their range.
- `fixtures` creates the schemas of all exported types of every folder in `test/valid-data`, with the default config, in one process per version. It does not use the type and config of each test, and it does not compare with `schema.json`. Against a version on TypeScript 6 it is skipped, unless `--workload fixtures` is given.

How to read the report:

- Requests are exact. With the same code they are equal on both sides, so any increase comes from the change. They exist only for versions on TypeScript 7.
- A time of `vega-lite` counts as faster or slower only when the ranges of base and head do not overlap. With the default options a change in total time below about 3% is not detected, and a change of 3% to 8% only on a quiet machine. Fewer than 3 rounds can give a wrong verdict.
- Times of single fixtures follow the load of the machine. With identical code they have differed by 40%. Use them only for large differences, such as version 2 against version 3.
- The fixture folders belong to the head. An older base can fail on a fixture or produce a different schema, which the report shows as the outcome of that fixture. Fixtures that fail on one side are left out of the totals.
- Between version 2 and version 3 only the total time is comparable, because the two compilers do different work while creating the program.

## CodSpeed

The workflow `.github/workflows/codspeed.yml` runs `bench/runner.mjs` under [CodSpeed](https://codspeed.io) on every pull request and on every push to `next`. It uses CPU simulation: each benchmark runs once under Valgrind, and CodSpeed estimates its CPU time from the instructions that ran.

- The benchmarks are `vega-lite` and one per fixture folder, named `fixtures/<folder>`. Five jobs share them. Shard 0 is `vega-lite`, and shards 1 to 4 split the fixtures by a hash of their names.
- A benchmark covers `createGenerator` and `createSchema` on a program that was created beforehand, after one unmeasured run of the same input.
- CodSpeed compares a pull request with the latest run of its base branch. Every commit is measured with its own fixtures, and a new fixture is a new benchmark without a base.
- `VALGRIND_OPTS` in the workflow keeps the compiler process out of Valgrind. Without it the jobs take many times longer.
- A result depends a little on what ran earlier in the same process. Adding or removing a fixture can therefore move other fixtures of its shard.

CodSpeed and `npm run bench` measure different things:

|              | CodSpeed                                                                                                     | `npm run bench`                                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| runs         | in CI, on every pull request and push to `next`                                                              | by hand                                                                                                                  |
| compares     | the pull request with the latest run of its base branch                                                      | the checkout with a published version, including version 2                                                               |
| measures     | simulated CPU time of the JavaScript in the process: the generator and the `typescript` client               | real time of program and schema creation, compiler requests, bytes and compiler time, and whether the output is the same |
| does not see | the compiler process, the time waiting for it, program creation, request counts as a number                  | time changes below about 3%                                                                                              |
| output       | a comment and the check `CodSpeed Performance Analysis` on the pull request, flame graphs on app.codspeed.io | `report.md`, `result.json` and CPU profiles in `bench/results`                                                           |

More compiler requests reach CodSpeed only as more work in the client. Use `npm run bench` to see them as a number.

Read the CodSpeed comment of a pull request with:

```sh
gh pr view <number> --json comments --jq '.comments[] | select(.body | contains("CODSPEED_PERFORMANCE_REPORT_COMMENT")) | .body'
```

The comment has a table with one row per benchmark that changed, with its value on base and head. The name of a benchmark links to its page on app.codspeed.io, which has its flame graph. The comment ends with the two commits that were compared.

The [CodSpeed MCP server](https://codspeed.io/docs/ai/mcp) gives the same data to an agent, after a person has signed in once. `compare_runs` returns the table for all benchmarks, and `query_flamegraph` with `base_run_id` returns the functions that changed between two runs. The URI of a benchmark is `bench/runner.mjs::<name>` and the runner mode is `Simulation`.

## Investigating a slowdown

1. On a pull request, start with the CodSpeed comment. A benchmark `fixtures/<folder>` is the folder `test/valid-data/<folder>`, so the slower benchmarks show which kind of type is affected. Open the flame graph of one of them, through its link or with `query_flamegraph`, and look for the functions of `src/` whose time grew. If the growth is in the `typescript` client, the change makes more or larger requests.
2. Get local numbers before changing anything: `npm run bench`. If the branch contains commits that are newer than the published `next`, the report includes their effect too. Compare with `git log v<base version>..HEAD -- src factory`.
3. Look at the requests first, for `vega-lite` and in the "All fixtures" block of the report. The fixtures with more requests show which kind of type is affected.
4. If the requests went up, find the new calls on the checker, on symbols and on types in `git diff origin/next -- src factory`. Typical fixes are a helper of `src/Utils/checkerCache.ts`, reading the syntax tree instead, one batched call instead of a call per node, and moving a call out of a path that runs for every instantiation of a generic type.
5. If the requests are equal and CodSpeed or the time of `vega-lite` shows a slowdown, run `npm run bench -- --profile --workload vega-lite` and compare `base.profile.txt` with `head.profile.txt` in the newest folder of `bench/results`. Start with the table of groups: `generator` is this repository, `waiting for the compiler` is time blocked on requests, `typescript package` is the client decoding responses and syntax trees. Then compare the lists of functions. Line numbers refer to the compiled JavaScript in `dist`. The `.cpuprofile` files open in Chrome DevTools and speedscope.
6. To look at one input in isolation, run the command line on it: `npm run --silent run -- --path test/valid-data/<name>/main.ts --type '*'`. Do not pass `*.ts` there, because it would include the test file and with it the generator's own sources.
7. After the fix, run the benchmark again and put the numbers of before and after in the pull request. CodSpeed measures the pushed commit and updates its comment.
