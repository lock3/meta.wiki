# Branch

This page exists to give a high level overview of branch state, and reference to specific revision numbers to build against.

### llvm core

The revision of llvm to build against.

Source repository: https://github.com/llvm-mirror/llvm

### clang

The revision of clang the compiler logic is based off of.

Source repository: https://github.com/llvm-mirror/clang

### libcxx

The revision of libcxx to build against.

Source repository: https://github.com/llvm-mirror/libcxx

### libcxxabi

The revision of libcxxabi to build against.

Source repository: https://github.com/llvm-mirror/libcxxabi

### Last Update

The last date the branch was synchronized with upstream.

## "Stable" Branches

These branches are considered relatively stable -- as stable as branches of an experimental compiler can be. If you're looking to test, or experiment with the compiler, these are the branches you should be looking at.

### feature/reflect

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |

Last Updated: 11/30/2018

### feature/metaprogramming

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 11/30/2018

## Dev Branches

These branches are temporary for specific feature, or bug fix development, and as such may have failures for large portions of the test suite.

### Generic 

As the specific branches are created and destroyed relatively quickly, to decrease the maintenance burden, and inaccuracies on this page, unless the branch is specifically listed, it should be built against the following revisions:

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 11/30/2018