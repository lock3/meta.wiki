This page exists to give a high level overview of branch state,
and to provide commits for building legacy branches.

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

These branches are considered relatively stable -- as stable as branches
of an experimental compiler can be. If you're looking to test, or
experiment with the compiler, these are the branches you should be looking at.

### feature/reflect

Upstream Commit: `e8752a9d1bcf7f68397d59cfe42eb304945dceec`

Last Updated: 10/18/2019

### feature/metaprogramming

Upstream Commit: `e8752a9d1bcf7f68397d59cfe42eb304945dceec`

Last Updated: 10/18/2019

## Dev Branches

These branches are temporary for specific feature, or bug fix development,
and as such may have failures for large portions of the test suite.

### Generic

As the specific branches are created and destroyed relatively quickly,
to decrease the maintenance burden, and inaccuracies on this page,
unless the branch is specifically listed, it is assumed to be based off of:

Upstream Commit: `e8752a9d1bcf7f68397d59cfe42eb304945dceec`

Last Updated: 10/18/2019

## Legacy Branches

These branches exists primarily for archival purposes,
and provide commits, and thereby context, prior to the mono-repo translation.

### old/feature/reflect

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 9a6583f43fa75305764c93648ad1395c733f1710 |
| clang        | 52b7de162365a8053201ad1c63342d7fe5dd4e16 |
| libcxx       | 437d5a5dcfa1fd87260622d0041bea91ba636754 |
| libcxxabi    | d8437551e708ba08a5fa8b3b098c2fe877f9a907 |

Last Updated: 10/18/2019

### old/feature/metaprogramming

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 9a6583f43fa75305764c93648ad1395c733f1710 |
| clang        | 52b7de162365a8053201ad1c63342d7fe5dd4e16 |
| libcxx       | 437d5a5dcfa1fd87260622d0041bea91ba636754 |
| libcxxabi    | d8437551e708ba08a5fa8b3b098c2fe877f9a907 |

Last Updated: 10/18/2019

### ans/feature/library

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | d2b54b2dcfd2b61ee4b71195a96b5912064df3a9 |
| clang        | faa9d11b755b3e108b0bb2811f821fe3b6da8499 |
| libcxx       | d6842df3f72987e90e30b759d4d4dee86cc40d08 |
| libcxxabi    | 5b813d65ca5eef17f382134042c6b27ab41bc166 |

Last Updated: 6/1/2019

### feature/sdg/expansion-update

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | d2b54b2dcfd2b61ee4b71195a96b5912064df3a9 |
| clang        | faa9d11b755b3e108b0bb2811f821fe3b6da8499 |
| libcxx       | d6842df3f72987e90e30b759d4d4dee86cc40d08 |
| libcxxabi    | 5b813d65ca5eef17f382134042c6b27ab41bc166 |

Last Updated: 6/1/2019

### feature/sdg/traits-lib

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | d2b54b2dcfd2b61ee4b71195a96b5912064df3a9 |
| clang        | faa9d11b755b3e108b0bb2811f821fe3b6da8499 |
| libcxx       | d6842df3f72987e90e30b759d4d4dee86cc40d08 |
| libcxxabi    | 5b813d65ca5eef17f382134042c6b27ab41bc166 |

Last Updated: 6/1/2019

### feature/sdg/required-auto

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | d2b54b2dcfd2b61ee4b71195a96b5912064df3a9 |
| clang        | faa9d11b755b3e108b0bb2811f821fe3b6da8499 |
| libcxx       | d6842df3f72987e90e30b759d4d4dee86cc40d08 |
| libcxxabi    | 5b813d65ca5eef17f382134042c6b27ab41bc166 |

Last Updated: 6/1/2019

### required-ovl

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 2/7/2019

### feature/sdg/required-fcn

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 2/7/2019

### feature/sdg/required-decl

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 2/7/2019

### sdg/feature/requires

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 2/7/2019

### feature/sdg/required-type

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 2/7/2019

### feature/sdg/using-extern

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 2/7/2019

### feature/sdg/block-frag

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 2/7/2019

### wcc/hotfix/odr

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 2/7/2019


### feature/sdg/expansion

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 2/7/2019

### feature/sdg/variadic-reification

| LLVM Product | Commit                                   |
| ------------ | ---------------------------------------- |
| llvm core    | 7175874d889263bcf034ea35884eed73c51b003e |
| clang        | 58546904c7d30c2140a5ffb212fbbff878bc32b4 |
| libcxx       | 2917004aedb591cb697af2de6482e4544bee1e4b |
| libcxxabi    | 2ecedcc0a1605ebeaa0afe3ab6fabe5dc8d5a2f8 |


Last Updated: 2/7/2019
