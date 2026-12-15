# Papa Parse 5.7.2 upstream test cases

`tests/test-cases.js` and `LICENSE` are unmodified copies from
https://github.com/mholt/PapaParse at tag `5.7.2`
(commit `c257ef2b0474e04df8d05392183cd883199e574f`, whose parent
`7fe53c8c46cf00f7b59db403af4f2a91eaa54dc4` is the npm package's `gitHead`; the
npm tarball holds the same bytes). Papa Parse is MIT licensed,
Copyright (c) 2015 Matthew Holt; see `LICENSE`.

SHA256 of `tests/test-cases.js`:
`b3cb1a0c43f0342cce5db2512707716db59aaddac208395b84bc2b001844deea`

Harness additions (not upstream files):

- `package.json` marks this folder as CommonJS so the upstream file loads as written.
- `papaparse.js` points the upstream `require('../papaparse.js')` at the pinned npm package.
- `test/papa-upstream.test.ts` runs the file under Vitest, adapting Mocha's `done` callbacks.
