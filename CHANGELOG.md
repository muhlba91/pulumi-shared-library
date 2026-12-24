# Changelog

## [2.0.0](https://github.com/muhlba91/pulumi-shared-library/compare/v1.0.0...v2.0.0) (2026-12-24)


### ⚠ BREAKING CHANGES

* gitlab actions secret.Create returns (pulumi.Output, error)
* github actions secret.Create returns an error and fails on a failed creation

### Features

* add iam condition and role attachment ([ae63ee6](https://github.com/muhlba91/pulumi-shared-library/commit/ae63ee6c9e5f39aad6dfdccc4ad5d33b82ee1810))
* return error from gitlab secret create ([46be2ca](https://github.com/muhlba91/pulumi-shared-library/commit/46be2caf9c41e9c47917bcac2dbd6477cfc48cd9))


### Bug Fixes

* align role attachment docs and naming ([5ef4b74](https://github.com/muhlba91/pulumi-shared-library/commit/5ef4b74a2b5cdfc2c97e69f8488bcd40e997febd))
* **ci:** add mise lock sidecars ([4764f08](https://github.com/muhlba91/pulumi-shared-library/commit/4764f088f0cefcad2f77cdbdb27ab9588043f29a))


### Miscellaneous Chores

* align code and docs to the style guide ([a0ab0e0](https://github.com/muhlba91/pulumi-shared-library/commit/a0ab0e04d7f6c76b785172bfee4dd77d67b9efa2))
* **ci:** add actionlint job ([c201cdf](https://github.com/muhlba91/pulumi-shared-library/commit/c201cdf763a0217b7c0d67e571011a849f826c8c))
* **deps:** update dependency go to v1.27.5 ([7682249](https://github.com/muhlba91/pulumi-shared-library/commit/7682249fccf5e42bffee6c9760a94bbaeb25dc2b))
* **deps:** update dependency golangci-lint to v2.16.0 ([16f027b](https://github.com/muhlba91/pulumi-shared-library/commit/16f027b9d215f0cb30506be710c9bbdf5ed61116))
* **deps:** update dependency rumdl to v0.3.11 ([feb6e0a](https://github.com/muhlba91/pulumi-shared-library/commit/feb6e0ab34af29fa9f251dd3c19d10575dfb01c5))
* **deps:** update dependency rumdl to v0.4.0 ([5c82ce2](https://github.com/muhlba91/pulumi-shared-library/commit/5c82ce2941c52a3f0501b3d530f537679d4664d8))
* **deps:** update dependency rumdl to v0.4.1 ([68d600f](https://github.com/muhlba91/pulumi-shared-library/commit/68d600ff370d6d100ce9112c288c12a8216df0e5))
* **deps:** update dependency rumdl to v0.4.2 ([32a3643](https://github.com/muhlba91/pulumi-shared-library/commit/32a36434b15b30c04796c656973fec5588ce0e7c))
* **deps:** update dependency rumdl to v0.4.3 ([4b90774](https://github.com/muhlba91/pulumi-shared-library/commit/4b90774feb4451ef1314e477f17c9d8a36998fb3))
* **deps:** update dependency rumdl to v0.4.4 ([35d4663](https://github.com/muhlba91/pulumi-shared-library/commit/35d46638b241026a9dd2292ae79f74bf14691489))
* **deps:** update github/codeql-action action to v4.39.5 ([1a73fb4](https://github.com/muhlba91/pulumi-shared-library/commit/1a73fb4a472d9fe719b6ef1f9383e37cba55e7b2))
* **deps:** update github/codeql-action action to v4.39.6 ([06e4c08](https://github.com/muhlba91/pulumi-shared-library/commit/06e4c08775c0ed00fedcf7748094d0258ac4eb11))
* **deps:** update github/codeql-action action to v4.39.7 ([630c507](https://github.com/muhlba91/pulumi-shared-library/commit/630c507f44857a683fbf3d785ee6de37858666dc))
* **deps:** update golangci/golangci-lint-action action to v10 ([6c384e1](https://github.com/muhlba91/pulumi-shared-library/commit/6c384e109157890ca50de4089001e8ee00990a73))
* **deps:** update googleapis/release-please-action digest to 21a2b05 ([64a2e10](https://github.com/muhlba91/pulumi-shared-library/commit/64a2e10ac6b71ff6c2a3b7fa01f7ab33ae2736af))
* **deps:** update googleapis/release-please-action digest to 27f1e90 ([5a4f53c](https://github.com/muhlba91/pulumi-shared-library/commit/5a4f53c2afd6a7a1993659dd0524fe6bd33ca1ca))
* **deps:** update googleapis/release-please-action digest to 551209b ([86fd534](https://github.com/muhlba91/pulumi-shared-library/commit/86fd534c08fe1aca4c96c3ff50244d36b60e8d06))
* **deps:** update googleapis/release-please-action digest to 668c1de ([0ede8ee](https://github.com/muhlba91/pulumi-shared-library/commit/0ede8eeb26cab27c5fa93bdb039a42a114ec862c))
* **deps:** update jdx/mise-action action to v5.4.0 ([30deac4](https://github.com/muhlba91/pulumi-shared-library/commit/30deac4c1bc840def44c7a9616444098a3beda2b))
* **deps:** update jdx/mise-action action to v5.5.0 ([42c667a](https://github.com/muhlba91/pulumi-shared-library/commit/42c667a72d187375a1e391597a4cceaf6195d6cd))
* **deps:** update jdx/mise-action action to v5.6.0 ([cff2204](https://github.com/muhlba91/pulumi-shared-library/commit/cff2204af611796ca8f13ce2b86dd2d7473e1727))
* **deps:** update jdx/mise-action action to v5.6.1 ([2b943db](https://github.com/muhlba91/pulumi-shared-library/commit/2b943db031ab937c0cad1d073b8bfeab60ebdddd))
* **deps:** update jdx/mise-action action to v5.6.2 ([8df7870](https://github.com/muhlba91/pulumi-shared-library/commit/8df7870844b15392ba6baea24860947fef76d340))
* **deps:** update jdx/mise-action action to v5.7.0 ([1a421bf](https://github.com/muhlba91/pulumi-shared-library/commit/1a421bf1199d4b7a71de758dd1580ac76e224d10))
* **deps:** update module github.com/pulumi/pulumi-aws/sdk/v7 to v7.56.0 ([b69b22c](https://github.com/muhlba91/pulumi-shared-library/commit/b69b22c794a05315def89a2c584a1050e03524ed))
* **deps:** update module github.com/pulumi/pulumi-aws/sdk/v7 to v7.58.0 ([635ed38](https://github.com/muhlba91/pulumi-shared-library/commit/635ed38b0fbfa7b8c8bdbb2d1cf17fc082366598))
* **deps:** update module github.com/pulumi/pulumi-gcp/sdk/v10 to v10.6.0 ([5cfa2a1](https://github.com/muhlba91/pulumi-shared-library/commit/5cfa2a157bb24785df6a7aead74a9884a28e3b12))
* **deps:** update module github.com/pulumi/pulumi-github/sdk/v6 to v6.15.2 ([aa2765b](https://github.com/muhlba91/pulumi-shared-library/commit/aa2765b645b3640b0482952f5c8ff0ca2a6ff268))
* **deps:** update module github.com/pulumi/pulumi-gitlab/sdk/v10 to v10.6.0 ([23d17d6](https://github.com/muhlba91/pulumi-shared-library/commit/23d17d61b74e0f0ad6fac6e590389fd88ee5f532))
* **deps:** update module github.com/pulumi/pulumi-hcloud/sdk to v1.44.0 ([1c84077](https://github.com/muhlba91/pulumi-shared-library/commit/1c84077fdd7fe4dfc8446181dd05189404eca0a4))
* **deps:** update module github.com/pulumi/pulumi-hcloud/sdk to v1.45.0 ([33715c5](https://github.com/muhlba91/pulumi-shared-library/commit/33715c5b862414081286dd36425dcc88e1a5b925))
* **deps:** update module github.com/pulumi/pulumi-kubernetes/sdk/v4 to v4.35.0 ([8293486](https://github.com/muhlba91/pulumi-shared-library/commit/8293486f6101e80699ea18b30c5c6ed362499a66))
* **deps:** update module github.com/pulumi/pulumi-kubernetes/sdk/v4 to v4.35.1 ([eb17576](https://github.com/muhlba91/pulumi-shared-library/commit/eb17576cd787e2acf2f0abb9d7ae80321b899158))
* **deps:** update module github.com/pulumi/pulumi-kubernetes/sdk/v4 to v4.35.2 ([adfc58e](https://github.com/muhlba91/pulumi-shared-library/commit/adfc58ed7132d909e82620b74dd424208ddb3c13))
* **deps:** update module github.com/pulumi/pulumi-postgresql/sdk/v3 to v3.18.4 ([e661b13](https://github.com/muhlba91/pulumi-shared-library/commit/e661b13eeb8200cb34d70a55e90d701f0c931c5c))
* **deps:** update module github.com/pulumi/pulumi-pulumiservice/sdk to v1.10.0 ([90f3eda](https://github.com/muhlba91/pulumi-shared-library/commit/90f3eda6363ec21235bf12b9d88f06940816ef27))
* **deps:** update module github.com/pulumi/pulumi-pulumiservice/sdk to v1.10.1 ([f6173b5](https://github.com/muhlba91/pulumi-shared-library/commit/f6173b5fa29cbd81282233c4f889bc5bdea49e3c))
* **deps:** update module github.com/pulumi/pulumi-pulumiservice/sdk to v1.11.0 ([b27050a](https://github.com/muhlba91/pulumi-shared-library/commit/b27050a6b848d92c69d87ab1943e200febfe7c38))
* **deps:** update module github.com/pulumi/pulumi-pulumiservice/sdk to v1.12.0 ([2bdea18](https://github.com/muhlba91/pulumi-shared-library/commit/2bdea1866690932d4a0cb39e65bab00196bf3363))
* **deps:** update module github.com/pulumi/pulumi-pulumiservice/sdk to v1.9.0 ([447f911](https://github.com/muhlba91/pulumi-shared-library/commit/447f91130882e714b523241a049dc9e8a9686e79))
* **deps:** update module github.com/pulumi/pulumi-random/sdk/v4 to v4.21.7 ([4e1d79e](https://github.com/muhlba91/pulumi-shared-library/commit/4e1d79e48973e0993a09a5330eb45a53e5b559f8))
* **deps:** update module github.com/pulumi/pulumi-tls/sdk/v5 to v5.6.4 ([cde2371](https://github.com/muhlba91/pulumi-shared-library/commit/cde2371486892446288e46878dfda1a65ffc333a))
* **deps:** update module github.com/pulumi/pulumi-vault/sdk/v7 to v7.15.1 ([38d5f47](https://github.com/muhlba91/pulumi-shared-library/commit/38d5f47803770ec779f63f6c5d36b6855a03d3c5))
* **deps:** update module github.com/pulumi/pulumi/sdk/v3 to v3.278.0 ([050e990](https://github.com/muhlba91/pulumi-shared-library/commit/050e9906384126298c6078b9f583a96cac30c88f))
* **deps:** update module github.com/pulumi/pulumi/sdk/v3 to v3.279.0 ([2af5c8c](https://github.com/muhlba91/pulumi-shared-library/commit/2af5c8c45c711e6940a4324933daa482fe6bff7d))
* **deps:** update module github.com/pulumi/pulumi/sdk/v3 to v3.280.0 ([f5ff56b](https://github.com/muhlba91/pulumi-shared-library/commit/f5ff56b90590b721b91d78e5842dbf32ae6ff127))
* **deps:** update module github.com/pulumi/pulumi/sdk/v3 to v3.281.0 ([5c6ffdf](https://github.com/muhlba91/pulumi-shared-library/commit/5c6ffdfd2e3f0d2aab787585f0842aac4f7191bf))
* **deps:** update module github.com/pulumi/pulumi/sdk/v3 to v3.282.0 ([61263bc](https://github.com/muhlba91/pulumi-shared-library/commit/61263bcbcd5fd9d2bf79ef4648f77fad9c66644e))
* **deps:** update module github.com/pulumi/pulumi/sdk/v3 to v3.283.0 ([42919e0](https://github.com/muhlba91/pulumi-shared-library/commit/42919e04581ccca8dfb0b44e960652b29f574f07))
* **deps:** update module github.com/pulumiverse/pulumi-scaleway/sdk to v1.63.0 ([50b4867](https://github.com/muhlba91/pulumi-shared-library/commit/50b486787647de22dd563c67a51a22d409b52931))
* **deps:** update module github.com/pulumiverse/pulumi-scaleway/sdk to v1.64.0 ([66815d2](https://github.com/muhlba91/pulumi-shared-library/commit/66815d219f6a3b8983abac1eb7c5527c27050422))
* **deps:** update module github.com/pulumiverse/pulumi-scaleway/sdk to v1.65.0 ([0188b99](https://github.com/muhlba91/pulumi-shared-library/commit/0188b993b594a348cfb34d180b3f2bbbcc15237f))
* **deps:** update node.js to v26.14.0 ([0161ee0](https://github.com/muhlba91/pulumi-shared-library/commit/0161ee003e1b005a3d10e93938186d7a37438a1e))
* **deps:** update pre-commit hook gitleaks/gitleaks to v8.30.1 ([d0b1ce9](https://github.com/muhlba91/pulumi-shared-library/commit/d0b1ce99a44f691dd636be09a744d092e7d8f00e))
* **deps:** update step-security/harden-runner action to v2.24.0 ([77062bc](https://github.com/muhlba91/pulumi-shared-library/commit/77062bc2a5913778ce428aa70f176d99fe8fa313))
* **deps:** update step-security/harden-runner action to v2.24.1 ([1887cd8](https://github.com/muhlba91/pulumi-shared-library/commit/1887cd81095fc9bf196f6f7ee9eb91fc41390ed0))
* **release:** set bootstrap sha ([304805b](https://github.com/muhlba91/pulumi-shared-library/commit/304805b7b3385b2fdbe6fd3cf4e947b3d5b7e579))
* replace markdownlint with rumdl ([c19f57b](https://github.com/muhlba91/pulumi-shared-library/commit/c19f57b5edfb65f3dee9ab08e3cbdffd13dc1230))
* update pre-commit config ([a3f667f](https://github.com/muhlba91/pulumi-shared-library/commit/a3f667fb3536885fc74415e00e07a5b516aa2bdf))
