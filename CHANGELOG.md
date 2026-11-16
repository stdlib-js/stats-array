# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2026-11-16)

<section class="features">

### Features

-   [`10b28fd`](https://github.com/stdlib-js/stdlib/commit/10b28fdb54393277d093066bf40c84412ca7601d) - add `stats/array/nanmidrange-by` [(#10273)](https://github.com/stdlib-js/stdlib/pull/10273)
-   [`f04bd84`](https://github.com/stdlib-js/stdlib/commit/f04bd8446b04ed6a0e45822b20dbccf45bcb2ef7) - add `stats/array/mskmaxabs` [(#10280)](https://github.com/stdlib-js/stdlib/pull/10280)
-   [`c7b5ae5`](https://github.com/stdlib-js/stdlib/commit/c7b5ae52a7ed0b5be7025ee3b93f8ae3f5d5aada) - add `stats/array/mskminabs` [(#10281)](https://github.com/stdlib-js/stdlib/pull/10281)
-   [`7ef3bae`](https://github.com/stdlib-js/stdlib/commit/7ef3bae65f5d876db0c56d57ab84ea52e7699b7d) - add `stats/array/nanmskmidrange` [(#10224)](https://github.com/stdlib-js/stdlib/pull/10224)
-   [`aec0634`](https://github.com/stdlib-js/stdlib/commit/aec0634d886bdade0dd7dd221bbe1bd655669594) - add `stats/array/rangeabs` [(#10227)](https://github.com/stdlib-js/stdlib/pull/10227)
-   [`2a8cda9`](https://github.com/stdlib-js/stdlib/commit/2a8cda98b404d0507e04c4c62d572726a08b015a) - add `stats/array/midrange-by` [(#10263)](https://github.com/stdlib-js/stdlib/pull/10263)
-   [`ab43b7f`](https://github.com/stdlib-js/stdlib/commit/ab43b7fff2a33d8e101f50d65d18bfa914dbfcf0) - add `stats/array/mskmidrange` [(#10221)](https://github.com/stdlib-js/stdlib/pull/10221)
-   [`c70d9ed`](https://github.com/stdlib-js/stdlib/commit/c70d9eda1f4465e886f967cf09fdc54f0b11900d) - add `stats/array/midrange` [(#10189)](https://github.com/stdlib-js/stdlib/pull/10189)
-   [`79a051f`](https://github.com/stdlib-js/stdlib/commit/79a051fbab0d43293a1cb71a92625c7dd2969bfa) - add `stats/array/nanmidrange` [(#10201)](https://github.com/stdlib-js/stdlib/pull/10201)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`ebec084`](https://github.com/stdlib-js/stdlib/commit/ebec0844648d51499375251f2da71a7016528245) - clamp only the upper bound and clean-up [(#16108)](https://github.com/stdlib-js/stdlib/pull/16108)

</section>

<!-- /.bug-fixes -->

<section class="commits">

### Commits

<details>

-   [`ebec084`](https://github.com/stdlib-js/stdlib/commit/ebec0844648d51499375251f2da71a7016528245) - **fix:** clamp only the upper bound and clean-up [(#16108)](https://github.com/stdlib-js/stdlib/pull/16108) _(by Philipp Burckhardt)_
-   [`fdbc822`](https://github.com/stdlib-js/stdlib/commit/fdbc82241f30438af95d53f451c1c4cd4523859f) - **chore:** remove unnecessary `format` calls [(#14520)](https://github.com/stdlib-js/stdlib/pull/14520) _(by Philipp Burckhardt)_
-   [`22fe7a6`](https://github.com/stdlib-js/stdlib/commit/22fe7a64a77d8fecc54da41dac870f2249b0c731) - **bench:** update benchmarks to use decimal literals [(#13849)](https://github.com/stdlib-js/stdlib/pull/13849) _(by Karan Anand)_
-   [`0f24d0d`](https://github.com/stdlib-js/stdlib/commit/0f24d0d9f742c471f083ad6c00df814e05053d12) - **docs:** update descriptions and comments [(#13451)](https://github.com/stdlib-js/stdlib/pull/13451) _(by Philipp Burckhardt)_
-   [`fdb8b08`](https://github.com/stdlib-js/stdlib/commit/fdb8b08c1f9958e65135790d30d4c7f9255c1710) - **docs:** update `stats/array` TypeScript declarations [(#12594)](https://github.com/stdlib-js/stdlib/pull/12594) _(by stdlib-bot)_
-   [`f59b324`](https://github.com/stdlib-js/stdlib/commit/f59b324c3c652580e17c4c4baae8168faab8af8c) - **docs:** fix typos and copy-paste errors in `stats` TypeScript declarations [(#12482)](https://github.com/stdlib-js/stdlib/pull/12482) _(by Philipp Burckhardt, Athan Reines)_
-   [`6713f62`](https://github.com/stdlib-js/stdlib/commit/6713f62064d52fe04ab65d773448a5882ff295ed) - **docs:** fix stale plural-function wording in `stats/array/stdev` [(#12325)](https://github.com/stdlib-js/stdlib/pull/12325) _(by Philipp Burckhardt)_
-   [`fd45d7b`](https://github.com/stdlib-js/stdlib/commit/fd45d7bc9b9f269802566772fd992b24df0725e7) - **docs:** align JSDoc throws ordering across `stats/array` outliers [(#11838)](https://github.com/stdlib-js/stdlib/pull/11838) _(by Philipp Burckhardt)_
-   [`db9343f`](https://github.com/stdlib-js/stdlib/commit/db9343fab98f282507251bac9547c713d5811cd7) - **bench:** refactor to use string interpolation in `stats/array` [(#11392)](https://github.com/stdlib-js/stdlib/pull/11392) _(by Karan Anand)_
-   [`db2c323`](https://github.com/stdlib-js/stdlib/commit/db2c3239074dab803cc302baa478c033ef4a1e3b) - **bench:** refactor to use string interpolation in `stats/array/stdev` [(#10792)](https://github.com/stdlib-js/stdlib/pull/10792) _(by Aniket Sonawane, Athan Reines)_
-   [`1ec3451`](https://github.com/stdlib-js/stdlib/commit/1ec34512653d2ce74a4b4fe9ad2a6392b56e4a93) - **bench:** refactor to use string interpolation in `stats/array/min` [(#10785)](https://github.com/stdlib-js/stdlib/pull/10785) _(by Aniket Sonawane)_
-   [`dec8616`](https://github.com/stdlib-js/stdlib/commit/dec8616925247d81da1800ab71c3fa0e5946a6db) - **bench:** refactor to use string interpolation in `stats/array/min-by` [(#10786)](https://github.com/stdlib-js/stdlib/pull/10786) _(by Aniket Sonawane)_
-   [`34f2f90`](https://github.com/stdlib-js/stdlib/commit/34f2f9060941e2dd7cd4840770547b1f8dc9f91f) - **bench:** refactor to use string interpolation in `stats/array/meankbn` [(#10787)](https://github.com/stdlib-js/stdlib/pull/10787) _(by Aniket Sonawane)_
-   [`bbd880b`](https://github.com/stdlib-js/stdlib/commit/bbd880b65fbd2ec9973e4308943da956767f23da) - **bench:** refactor to use string interpolation in `stats/array/minsorted` [(#10788)](https://github.com/stdlib-js/stdlib/pull/10788) _(by Aniket Sonawane)_
-   [`ffd68a0`](https://github.com/stdlib-js/stdlib/commit/ffd68a0037f7a409a5ada4ebfa75426eaa256bd2) - **bench:** refactor to use string interpolation in `stats/array/variancewd` [(#10789)](https://github.com/stdlib-js/stdlib/pull/10789) _(by Aniket Sonawane)_
-   [`5e973f5`](https://github.com/stdlib-js/stdlib/commit/5e973f5a2ee811f5b21a6ed17d5bb6ddb851846e) - **bench:** refactor to use string interpolation in `stats/array/stdevch` [(#10790)](https://github.com/stdlib-js/stdlib/pull/10790) _(by Aniket Sonawane)_
-   [`0fd3a03`](https://github.com/stdlib-js/stdlib/commit/0fd3a037ad4b606f6bca2242cb8d3352ffb3363c) - **bench:** refactor to use string interpolation in `stats/array/stdevpn` [(#10791)](https://github.com/stdlib-js/stdlib/pull/10791) _(by Aniket Sonawane)_
-   [`e506e10`](https://github.com/stdlib-js/stdlib/commit/e506e10c96aef1b8f8d9a48ed9c6d289e81a763d) - **docs:** fix spelling _(by Athan Reines)_
-   [`33e3d9f`](https://github.com/stdlib-js/stdlib/commit/33e3d9f96ce3fc32b31dd3f46a017c92b73b0425) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`10b28fd`](https://github.com/stdlib-js/stdlib/commit/10b28fdb54393277d093066bf40c84412ca7601d) - **feat:** add `stats/array/nanmidrange-by` [(#10273)](https://github.com/stdlib-js/stdlib/pull/10273) _(by Om-A-osc, Philipp Burckhardt, Sachin Pangal)_
-   [`f04bd84`](https://github.com/stdlib-js/stdlib/commit/f04bd8446b04ed6a0e45822b20dbccf45bcb2ef7) - **feat:** add `stats/array/mskmaxabs` [(#10280)](https://github.com/stdlib-js/stdlib/pull/10280) _(by Sachin Pangal)_
-   [`c7b5ae5`](https://github.com/stdlib-js/stdlib/commit/c7b5ae52a7ed0b5be7025ee3b93f8ae3f5d5aada) - **feat:** add `stats/array/mskminabs` [(#10281)](https://github.com/stdlib-js/stdlib/pull/10281) _(by Sachin Pangal)_
-   [`7ef3bae`](https://github.com/stdlib-js/stdlib/commit/7ef3bae65f5d876db0c56d57ab84ea52e7699b7d) - **feat:** add `stats/array/nanmskmidrange` [(#10224)](https://github.com/stdlib-js/stdlib/pull/10224) _(by Sachin Pangal, stdlib-bot)_
-   [`aec0634`](https://github.com/stdlib-js/stdlib/commit/aec0634d886bdade0dd7dd221bbe1bd655669594) - **feat:** add `stats/array/rangeabs` [(#10227)](https://github.com/stdlib-js/stdlib/pull/10227) _(by Sachin Pangal)_
-   [`2a8cda9`](https://github.com/stdlib-js/stdlib/commit/2a8cda98b404d0507e04c4c62d572726a08b015a) - **feat:** add `stats/array/midrange-by` [(#10263)](https://github.com/stdlib-js/stdlib/pull/10263) _(by Sachin Pangal, Philipp Burckhardt)_
-   [`ab43b7f`](https://github.com/stdlib-js/stdlib/commit/ab43b7fff2a33d8e101f50d65d18bfa914dbfcf0) - **feat:** add `stats/array/mskmidrange` [(#10221)](https://github.com/stdlib-js/stdlib/pull/10221) _(by Sachin Pangal, Philipp Burckhardt)_
-   [`c70d9ed`](https://github.com/stdlib-js/stdlib/commit/c70d9eda1f4465e886f967cf09fdc54f0b11900d) - **feat:** add `stats/array/midrange` [(#10189)](https://github.com/stdlib-js/stdlib/pull/10189) _(by Sachin Pangal)_
-   [`79a051f`](https://github.com/stdlib-js/stdlib/commit/79a051fbab0d43293a1cb71a92625c7dd2969bfa) - **feat:** add `stats/array/nanmidrange` [(#10201)](https://github.com/stdlib-js/stdlib/pull/10201) _(by Sachin Pangal, stdlib-bot)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 6 people contributed to this release. Thank you to the following contributors:

-   Aniket Sonawane
-   Athan Reines
-   Karan Anand
-   Om-A-osc
-   Philipp Burckhardt
-   Sachin Pangal

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.1">

## 0.1.1 (2026-02-08)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.1.0">

## 0.1.0 (2026-01-31)

<section class="features">

### Features

-   [`66f5e9d`](https://github.com/stdlib-js/stdlib/commit/66f5e9dd712a3448b777f5b318a4cb316252fd45) - update `stats/array` TypeScript declarations
-   [`736e2ec`](https://github.com/stdlib-js/stdlib/commit/736e2ecb55d3f408c5cc4370206bc221207df319) - add missing `stats/array` exports to namespace
-   [`dc7133c`](https://github.com/stdlib-js/stdlib/commit/dc7133ce521ff84759cb75e0c1955cfe38de220f) - add `stats/array/nanstdevyc` [(#7658)](https://github.com/stdlib-js/stdlib/pull/7658)
-   [`6f6f7ba`](https://github.com/stdlib-js/stdlib/commit/6f6f7bacbc5480068b07969112a20fb9ed3bde15) - add `stats/array/nanstdevwd` [(#7657)](https://github.com/stdlib-js/stdlib/pull/7657)
-   [`b5e028e`](https://github.com/stdlib-js/stdlib/commit/b5e028e71bd38e4a6e13f6c52ad8ebfe94b11711) - add `stats/array/nanstdevtk` [(#7656)](https://github.com/stdlib-js/stdlib/pull/7656)
-   [`692b133`](https://github.com/stdlib-js/stdlib/commit/692b1330473b00a12db88ff52c7975a3e203ec71) - add `stats/array/nanstdevpn` [(#7655)](https://github.com/stdlib-js/stdlib/pull/7655)
-   [`3447088`](https://github.com/stdlib-js/stdlib/commit/3447088db3fbd5cb9b1e5a6146969277e2e375e8) - add `stats/array/nanstdev` [(#7652)](https://github.com/stdlib-js/stdlib/pull/7652)
-   [`a3f89b4`](https://github.com/stdlib-js/stdlib/commit/a3f89b4b7e3a642a9efad7e83893ad8b29fa96b3) - add `stats/array/nanstdevch` [(#7654)](https://github.com/stdlib-js/stdlib/pull/7654)
-   [`c08c615`](https://github.com/stdlib-js/stdlib/commit/c08c6152cebe101c5fb16668a708f876cc6c69e3) - add `stats/array/nanvariance` [(#7667)](https://github.com/stdlib-js/stdlib/pull/7667)
-   [`1eff904`](https://github.com/stdlib-js/stdlib/commit/1eff904ba1b4cf11d0a9908932212d419feda2f6) - add `stats/array/nanvariancepn` [(#7666)](https://github.com/stdlib-js/stdlib/pull/7666)
-   [`148bde4`](https://github.com/stdlib-js/stdlib/commit/148bde49c5a7937d6815cbeae7359864c5e04723) - add `stats/array/nanvariancech` [(#7668)](https://github.com/stdlib-js/stdlib/pull/7668)
-   [`2cd5e79`](https://github.com/stdlib-js/stdlib/commit/2cd5e794d0dd839722394961b2391ad834acc1ae) - add `stats/array/nanvariancewd` [(#7670)](https://github.com/stdlib-js/stdlib/pull/7670)
-   [`ae5c67b`](https://github.com/stdlib-js/stdlib/commit/ae5c67b8e09fd854d60dc1a5bffc165c49137973) - add `stats/array/nanvarianceyc` [(#7671)](https://github.com/stdlib-js/stdlib/pull/7671)
-   [`472e0d6`](https://github.com/stdlib-js/stdlib/commit/472e0d63461ac223557f1bb0a0ac9407d4cc6b4a) - add `stats/array/nanvariancetk` [(#7669)](https://github.com/stdlib-js/stdlib/pull/7669)
-   [`8c140c1`](https://github.com/stdlib-js/stdlib/commit/8c140c149134fa06a098b8876785a870fdaf6dbd) - add `stdev`, `stdevch`, `stdevpn`, `stdevtk`, `stdevwd`, and `stdevyc` to namespace
-   [`00aa2c3`](https://github.com/stdlib-js/stdlib/commit/00aa2c3ea08a8c03b6aed11fb2e4063fe3ede82c) - add `variance`, `variancech`, `variancepn`, `variancetk`, and `variancewd` to namespace
-   [`7e0b97b`](https://github.com/stdlib-js/stdlib/commit/7e0b97b2994d89ca1577175fd2c1f58db011ce6c) - add `nanrangeBy` and `rangeBy` to namespace
-   [`28f0484`](https://github.com/stdlib-js/stdlib/commit/28f0484189addefe6eda8fef0c56237941e24138) - add `nanmskmax`, `nanmskmin`, and `nanmskrange` to namespace
-   [`7599ea8`](https://github.com/stdlib-js/stdlib/commit/7599ea833510057ded6f47b9923aaa50364ad25e) - add `nanmean`, `nanmeanors`, `nanmeanpn`, and `nanmeanwd` to namespace
-   [`69386b4`](https://github.com/stdlib-js/stdlib/commit/69386b4cc0a71b0eaf697c039c103fde940653f3) - add `meankbn`, `meankbn2`, `meanors`, `meanpn`, `meanpw`, and `meanwd` to namespace
-   [`c26050b`](https://github.com/stdlib-js/stdlib/commit/c26050b5f999f106591434ff1fc6675c892a617b) - add `stats/array/stdev` [(#7475)](https://github.com/stdlib-js/stdlib/pull/7475)
-   [`d43d8be`](https://github.com/stdlib-js/stdlib/commit/d43d8be018d9b1fab2253628a24c50422afbad56) - add `stats/array/stdevch` [(#7580)](https://github.com/stdlib-js/stdlib/pull/7580)
-   [`bcba300`](https://github.com/stdlib-js/stdlib/commit/bcba3007051b36b929a946fc77aa3e737f0e45fc) - add `stats/array/stdevtk` [(#7581)](https://github.com/stdlib-js/stdlib/pull/7581)
-   [`0dd627d`](https://github.com/stdlib-js/stdlib/commit/0dd627d856996957e2d40ecb64429e18e475fe1b) - add `stats/array/stdevwd` [(#7582)](https://github.com/stdlib-js/stdlib/pull/7582)
-   [`97cc0f2`](https://github.com/stdlib-js/stdlib/commit/97cc0f26a74fb2376538bdd44d42f0adab596a2e) - add `stats/array/stdevyc` [(#7583)](https://github.com/stdlib-js/stdlib/pull/7583)
-   [`65ce21c`](https://github.com/stdlib-js/stdlib/commit/65ce21c5809bf9ca8f63218a29b4a93a527810df) - add `stats/array/stdevpn` [(#7556)](https://github.com/stdlib-js/stdlib/pull/7556)
-   [`4b0ff12`](https://github.com/stdlib-js/stdlib/commit/4b0ff12bdb163c8e9a70f84703551ac1e1b210c5) - add `stats/array/nanrange-by` [(#7564)](https://github.com/stdlib-js/stdlib/pull/7564)
-   [`c87a3f5`](https://github.com/stdlib-js/stdlib/commit/c87a3f551554f1019d20d21175f2293a9e0c3f42) - add `stats/array/range-by` [(#7552)](https://github.com/stdlib-js/stdlib/pull/7552)
-   [`f304f03`](https://github.com/stdlib-js/stdlib/commit/f304f0337148d8fefad35cf2a022db107e0eeef0) - add `stats/array/variance` [(#7525)](https://github.com/stdlib-js/stdlib/pull/7525)
-   [`c7d89fd`](https://github.com/stdlib-js/stdlib/commit/c7d89fd8cdf7f79f8725dcf3d069d1e7376f79b6) - add `stats/array/variancech` [(#7526)](https://github.com/stdlib-js/stdlib/pull/7526)
-   [`72f9e40`](https://github.com/stdlib-js/stdlib/commit/72f9e40f4e09c434f777d2ddc1e0ebb80faed109) - add `stats/array/variancepn` [(#7484)](https://github.com/stdlib-js/stdlib/pull/7484)
-   [`9ffead9`](https://github.com/stdlib-js/stdlib/commit/9ffead9ad0296f08f24d90f3a766677b6c0f478d) - add `stats/array/variancetk` [(#7483)](https://github.com/stdlib-js/stdlib/pull/7483)
-   [`7aa570d`](https://github.com/stdlib-js/stdlib/commit/7aa570dd5d22ef8359fad63fcc4110fe4fd05b38) - add `stats/array/variancewd` [(#7485)](https://github.com/stdlib-js/stdlib/pull/7485)
-   [`1c56b53`](https://github.com/stdlib-js/stdlib/commit/1c56b532d50cb9b37249c16134c446104eb0d312) - add `stats/array/nanmskrange` [(#7514)](https://github.com/stdlib-js/stdlib/pull/7514)
-   [`0643fd0`](https://github.com/stdlib-js/stdlib/commit/0643fd07c0eb6f7121779983d576e8bc365bce57) - add `stats/array/nanmskmin` [(#7474)](https://github.com/stdlib-js/stdlib/pull/7474)
-   [`e9db84c`](https://github.com/stdlib-js/stdlib/commit/e9db84cb4f7cd1ff37610460be44f85bb2b2f102) - add `stats/array/nanmeanors` [(#7388)](https://github.com/stdlib-js/stdlib/pull/7388)
-   [`ca7d8db`](https://github.com/stdlib-js/stdlib/commit/ca7d8db0c967ca8d63def4aa1470fa0d9510988e) - add `stats/array/nanmeanwd` [(#7389)](https://github.com/stdlib-js/stdlib/pull/7389)
-   [`dc47648`](https://github.com/stdlib-js/stdlib/commit/dc476482499638e8c56a512a885e75672ecf198c) - add `stats/array/nanmeanpn` [(#7386)](https://github.com/stdlib-js/stdlib/pull/7386)
-   [`fba6fde`](https://github.com/stdlib-js/stdlib/commit/fba6fde65ac6c330bfc16ef31b9669198a2f634f) - add `stats/array/nanmskmax` [(#7413)](https://github.com/stdlib-js/stdlib/pull/7413)
-   [`a8ecaa2`](https://github.com/stdlib-js/stdlib/commit/a8ecaa202d4fe5be9edd427265914cd44465e4b8) - add `stats/array/nanmean` [(#6997)](https://github.com/stdlib-js/stdlib/pull/6997)
-   [`ac0fabd`](https://github.com/stdlib-js/stdlib/commit/ac0fabd8ad3e04cb2122fd6a09ff06cfb96fc69b) - add `stats/array/meanpw` [(#7324)](https://github.com/stdlib-js/stdlib/pull/7324)
-   [`0efb31b`](https://github.com/stdlib-js/stdlib/commit/0efb31b3c0a60f774b7d036bb5371ca2ca501ea8) - add `stats/array/meanors` [(#7322)](https://github.com/stdlib-js/stdlib/pull/7322)
-   [`673daed`](https://github.com/stdlib-js/stdlib/commit/673daeda69327c54cfbbd1fd64caf62e677c4135) - add `stats/array/meanwd` [(#7325)](https://github.com/stdlib-js/stdlib/pull/7325)
-   [`dff9fff`](https://github.com/stdlib-js/stdlib/commit/dff9fffb24fef9ea34dac1ca6dd81566ff8d4d04) - add `stats/array/meanpn` [(#7323)](https://github.com/stdlib-js/stdlib/pull/7323)
-   [`38c6617`](https://github.com/stdlib-js/stdlib/commit/38c6617ae2a0d4daaedb5930780ef2e573d78c0e) - add `stats/array/meankbn2` [(#7311)](https://github.com/stdlib-js/stdlib/pull/7311)
-   [`65a4e0a`](https://github.com/stdlib-js/stdlib/commit/65a4e0a36cb9d4da394524253859a14b6a338b6c) - add `stats/array/meankbn` [(#7307)](https://github.com/stdlib-js/stdlib/pull/7307)
-   [`594c25e`](https://github.com/stdlib-js/stdlib/commit/594c25e8249490ec5ec4260dd905182bf0f4d678) - add `nanminabs` to namespace
-   [`136ca52`](https://github.com/stdlib-js/stdlib/commit/136ca52ec582b34c3db18aa4518b30913342d200) - add `range` to namespace
-   [`f79d4cd`](https://github.com/stdlib-js/stdlib/commit/f79d4cdaf435ae70d3ac76ec97ea63c811fa4bee) - add `nanminBy` to namespace
-   [`3afa57d`](https://github.com/stdlib-js/stdlib/commit/3afa57d69c9ae440a70b6771c9b28b42e657b159) - add `stats/array/nanmin-by` [(#7255)](https://github.com/stdlib-js/stdlib/pull/7255)
-   [`64699f8`](https://github.com/stdlib-js/stdlib/commit/64699f8a9e131d510c0904e6d1216d787af5236b) - add `stats/array/range` [(#6706)](https://github.com/stdlib-js/stdlib/pull/6706)
-   [`223ace2`](https://github.com/stdlib-js/stdlib/commit/223ace2eeeabb389a306d0f7fdc06b08332c1457) - add `stats/array/nanminabs` [(#7225)](https://github.com/stdlib-js/stdlib/pull/7225)
-   [`6a582d2`](https://github.com/stdlib-js/stdlib/commit/6a582d2d70bb992927c3ff8790dbb06376921f71) - add `nanmaxabs` and `nanrange` to namespace
-   [`9c7fa03`](https://github.com/stdlib-js/stdlib/commit/9c7fa0344102be742e9a7f100a7d9490d700da41) - add `nanmaxBy` to namespace
-   [`937d30e`](https://github.com/stdlib-js/stdlib/commit/937d30e922d22d2d1630adb696a423c5f29fffe4) - add `stats/array/nanmax-by` [(#7204)](https://github.com/stdlib-js/stdlib/pull/7204)
-   [`f66ef4f`](https://github.com/stdlib-js/stdlib/commit/f66ef4f470b76550b1634371cbaa1a4ab6c54b3b) - add `stats/array/nanmaxabs` [(#7172)](https://github.com/stdlib-js/stdlib/pull/7172)
-   [`ec8118b`](https://github.com/stdlib-js/stdlib/commit/ec8118b138efccc2c6440716635b422843f9a184) - add `stats/array/nanrange` [(#7178)](https://github.com/stdlib-js/stdlib/pull/7178)
-   [`4905a27`](https://github.com/stdlib-js/stdlib/commit/4905a27a366974bb37b57d26eb238c2713797132) - add `minBy` to namespace
-   [`5501d03`](https://github.com/stdlib-js/stdlib/commit/5501d03eff68bf9916ae5daff0ce8d8aa1b561b8) - add `stats/array/min-by` [(#7155)](https://github.com/stdlib-js/stdlib/pull/7155)
-   [`e9e996f`](https://github.com/stdlib-js/stdlib/commit/e9e996f3b7b37ebea1332bd7e55af23856b61e6b) - add aliases to namespace
-   [`3a14e6d`](https://github.com/stdlib-js/stdlib/commit/3a14e6d7972bfa6bae72f1f7f96968e369e9b90c) - add `stats/array` namespace
-   [`8908678`](https://github.com/stdlib-js/stdlib/commit/8908678437284667ba0c50725224998ed9c58f9c) - add `stats/array/max-by` [(#7130)](https://github.com/stdlib-js/stdlib/pull/7130)
-   [`2385da4`](https://github.com/stdlib-js/stdlib/commit/2385da4d81efbff565e8ce9ba9bcaaa61b31fb73) - add `stats/array/mediansorted` [(#7106)](https://github.com/stdlib-js/stdlib/pull/7106)
-   [`cb3fa68`](https://github.com/stdlib-js/stdlib/commit/cb3fa68c5fad6c21471d7da1f78825f35f8ce41e) - add `stats/array/nanmin` [(#6971)](https://github.com/stdlib-js/stdlib/pull/6971)
-   [`18f3021`](https://github.com/stdlib-js/stdlib/commit/18f30213289be76f6b493139aa4634a990fd5fb5) - add `stats/array/mskrange` [(#6990)](https://github.com/stdlib-js/stdlib/pull/6990)
-   [`be17e93`](https://github.com/stdlib-js/stdlib/commit/be17e93e426e1700d0cd3ad16a939fb4e7257a73) - add `stats/array/mean` [(#6982)](https://github.com/stdlib-js/stdlib/pull/6982)
-   [`20722e9`](https://github.com/stdlib-js/stdlib/commit/20722e90b056895df0597a4a7933661192c6ed13) - add `stats/array/mskmin` [(#6963)](https://github.com/stdlib-js/stdlib/pull/6963)
-   [`e9b6d47`](https://github.com/stdlib-js/stdlib/commit/e9b6d47ac953663cc012367851e342677ab2d375) - add `stats/array/minsorted` [(#6940)](https://github.com/stdlib-js/stdlib/pull/6940)
-   [`39a5bf0`](https://github.com/stdlib-js/stdlib/commit/39a5bf0e63a29726ffecfa8b4a621d90b95733b7) - add `stats/array/minabs` [(#6910)](https://github.com/stdlib-js/stdlib/pull/6910)
-   [`3d9063e`](https://github.com/stdlib-js/stdlib/commit/3d9063e1c739d5740cfaf15727669cba3c7c31b3) - add `stats/array/maxsorted` [(#6884)](https://github.com/stdlib-js/stdlib/pull/6884)
-   [`acbc377`](https://github.com/stdlib-js/stdlib/commit/acbc377067de86f0b986b8fdf5bebb664bc824ec) - add `stats/array/maxabs` [(#6883)](https://github.com/stdlib-js/stdlib/pull/6883)
-   [`f5e0d67`](https://github.com/stdlib-js/stdlib/commit/f5e0d670e1b8d9279b270518b4e85e70cdf8f317) - add `stats/array/min` [(#6701)](https://github.com/stdlib-js/stdlib/pull/6701)
-   [`e60e690`](https://github.com/stdlib-js/stdlib/commit/e60e6902d0e0d0294c60420b8aca1d37fbc46017) - add `stats/array/mskmax`
-   [`e532836`](https://github.com/stdlib-js/stdlib/commit/e53283646a28ad1e1e176a61944f9e9b1361c581) - add `stats/array/nanmax`
-   [`11c00ff`](https://github.com/stdlib-js/stdlib/commit/11c00ffd0eeae29f3137fdc5ddbfb02c45223bf9) - add `stats/array/varianceyc`
-   [`1e49c99`](https://github.com/stdlib-js/stdlib/commit/1e49c9933665cf4c16ff96b81f3b4058f02be99c) - add `stats/array/max`

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`2a0ea7f`](https://github.com/stdlib-js/stdlib/commit/2a0ea7feb22806685fef9eac8a32d7012dab7adc) - use correct package names in package.json

</section>

<!-- /.bug-fixes -->

<section class="commits">

### Commits

<details>

-   [`2035f34`](https://github.com/stdlib-js/stdlib/commit/2035f344a1a469278042b7532f034dc6119933b3) - **docs:** add function documentation _(by Athan Reines)_
-   [`5f5bb2d`](https://github.com/stdlib-js/stdlib/commit/5f5bb2d4277a24000b57fb07bc28d821500cd7e8) - **docs:** update namespace table of contents [(#8425)](https://github.com/stdlib-js/stdlib/pull/8425) _(by stdlib-bot, Athan Reines)_
-   [`66f5e9d`](https://github.com/stdlib-js/stdlib/commit/66f5e9dd712a3448b777f5b318a4cb316252fd45) - **feat:** update `stats/array` TypeScript declarations _(by Philipp Burckhardt)_
-   [`82be305`](https://github.com/stdlib-js/stdlib/commit/82be305dfecc75ac71e18dbed841aa6f8022e7be) - **docs:** clean-up TSDoc examples _(by Philipp Burckhardt)_
-   [`736e2ec`](https://github.com/stdlib-js/stdlib/commit/736e2ecb55d3f408c5cc4370206bc221207df319) - **feat:** add missing `stats/array` exports to namespace _(by Philipp Burckhardt)_
-   [`842892d`](https://github.com/stdlib-js/stdlib/commit/842892db70da69098d8fb271ea19ae45c09a8a0e) - **test:** use .strictEqual() instead of .equal() and fix lint errors _(by Philipp Burckhardt)_
-   [`07d7a23`](https://github.com/stdlib-js/stdlib/commit/07d7a2388a8916c3f70c18abcc51b4086898bb1a) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`fb392ac`](https://github.com/stdlib-js/stdlib/commit/fb392ac4d71e19a7c67a55e896b02f37f2532895) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`e4f8248`](https://github.com/stdlib-js/stdlib/commit/e4f8248932a64a941c0d0ce77ea312b235538440) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`2b60991`](https://github.com/stdlib-js/stdlib/commit/2b60991ba7ea2b01b7255f1db6495372b7acf22e) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`a4c984e`](https://github.com/stdlib-js/stdlib/commit/a4c984e1cd0ee9c733b6575c8a2bf669c1ac1190) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`fd741a4`](https://github.com/stdlib-js/stdlib/commit/fd741a47f8c8efb5db781409587903f99470a05e) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`dc7133c`](https://github.com/stdlib-js/stdlib/commit/dc7133ce521ff84759cb75e0c1955cfe38de220f) - **feat:** add `stats/array/nanstdevyc` [(#7658)](https://github.com/stdlib-js/stdlib/pull/7658) _(by Gururaj Gurram)_
-   [`6f6f7ba`](https://github.com/stdlib-js/stdlib/commit/6f6f7bacbc5480068b07969112a20fb9ed3bde15) - **feat:** add `stats/array/nanstdevwd` [(#7657)](https://github.com/stdlib-js/stdlib/pull/7657) _(by Gururaj Gurram)_
-   [`b5e028e`](https://github.com/stdlib-js/stdlib/commit/b5e028e71bd38e4a6e13f6c52ad8ebfe94b11711) - **feat:** add `stats/array/nanstdevtk` [(#7656)](https://github.com/stdlib-js/stdlib/pull/7656) _(by Gururaj Gurram)_
-   [`692b133`](https://github.com/stdlib-js/stdlib/commit/692b1330473b00a12db88ff52c7975a3e203ec71) - **feat:** add `stats/array/nanstdevpn` [(#7655)](https://github.com/stdlib-js/stdlib/pull/7655) _(by Gururaj Gurram)_
-   [`27435b3`](https://github.com/stdlib-js/stdlib/commit/27435b36d50175f885a99d5a4e17c999225a9533) - **docs:** remove trailing empty lines [(#7701)](https://github.com/stdlib-js/stdlib/pull/7701) _(by stdlib-bot)_
-   [`599039a`](https://github.com/stdlib-js/stdlib/commit/599039a0832889aaec19083e6d918e519edddb00) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`3e5f087`](https://github.com/stdlib-js/stdlib/commit/3e5f087480788b58307242117587a8564114519f) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`61c4728`](https://github.com/stdlib-js/stdlib/commit/61c4728812031ccccd496101dd7a87d13782b562) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`680b881`](https://github.com/stdlib-js/stdlib/commit/680b8812b7444a45b2d92c2c1c55ce29ab2366a4) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`2dc1303`](https://github.com/stdlib-js/stdlib/commit/2dc13030ffbb6ce3701cfdbb8fab4b648fe37fc4) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`ba4ee56`](https://github.com/stdlib-js/stdlib/commit/ba4ee5616dfe77f6c5254024aab2b8183f2c4232) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`3447088`](https://github.com/stdlib-js/stdlib/commit/3447088db3fbd5cb9b1e5a6146969277e2e375e8) - **feat:** add `stats/array/nanstdev` [(#7652)](https://github.com/stdlib-js/stdlib/pull/7652) _(by Gururaj Gurram, Athan Reines)_
-   [`1b65a25`](https://github.com/stdlib-js/stdlib/commit/1b65a2501f3f98168a8528532bdcadacaea818b8) - **style:** remove backticks _(by Athan Reines)_
-   [`ba735e1`](https://github.com/stdlib-js/stdlib/commit/ba735e18b51ccf5709eb5d95418f0e39bdb86e99) - **docs:** fix typo _(by Athan Reines)_
-   [`5388bba`](https://github.com/stdlib-js/stdlib/commit/5388bba36044d2de93dacb0134c6e5539b02928c) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`a3f89b4`](https://github.com/stdlib-js/stdlib/commit/a3f89b4b7e3a642a9efad7e83893ad8b29fa96b3) - **feat:** add `stats/array/nanstdevch` [(#7654)](https://github.com/stdlib-js/stdlib/pull/7654) _(by Gururaj Gurram, Athan Reines)_
-   [`5d6b241`](https://github.com/stdlib-js/stdlib/commit/5d6b24158bfaf492d511bb1fe3460e15c3634f5b) - **docs:** update notes and copy _(by Athan Reines)_
-   [`c08c615`](https://github.com/stdlib-js/stdlib/commit/c08c6152cebe101c5fb16668a708f876cc6c69e3) - **feat:** add `stats/array/nanvariance` [(#7667)](https://github.com/stdlib-js/stdlib/pull/7667) _(by Gururaj Gurram, Athan Reines)_
-   [`1eff904`](https://github.com/stdlib-js/stdlib/commit/1eff904ba1b4cf11d0a9908932212d419feda2f6) - **feat:** add `stats/array/nanvariancepn` [(#7666)](https://github.com/stdlib-js/stdlib/pull/7666) _(by Gururaj Gurram, Athan Reines)_
-   [`148bde4`](https://github.com/stdlib-js/stdlib/commit/148bde49c5a7937d6815cbeae7359864c5e04723) - **feat:** add `stats/array/nanvariancech` [(#7668)](https://github.com/stdlib-js/stdlib/pull/7668) _(by Gururaj Gurram, Athan Reines)_
-   [`2cd5e79`](https://github.com/stdlib-js/stdlib/commit/2cd5e794d0dd839722394961b2391ad834acc1ae) - **feat:** add `stats/array/nanvariancewd` [(#7670)](https://github.com/stdlib-js/stdlib/pull/7670) _(by Gururaj Gurram, Athan Reines)_
-   [`ae5c67b`](https://github.com/stdlib-js/stdlib/commit/ae5c67b8e09fd854d60dc1a5bffc165c49137973) - **feat:** add `stats/array/nanvarianceyc` [(#7671)](https://github.com/stdlib-js/stdlib/pull/7671) _(by Gururaj Gurram, Athan Reines)_
-   [`472e0d6`](https://github.com/stdlib-js/stdlib/commit/472e0d63461ac223557f1bb0a0ac9407d4cc6b4a) - **feat:** add `stats/array/nanvariancetk` [(#7669)](https://github.com/stdlib-js/stdlib/pull/7669) _(by Gururaj Gurram, Athan Reines)_
-   [`028d338`](https://github.com/stdlib-js/stdlib/commit/028d338ec185c667fb62c8dafe7011a60287ad3a) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`8c107ba`](https://github.com/stdlib-js/stdlib/commit/8c107ba16d7d2b6e4a37fc8fbbdf54553385414c) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`b9f9779`](https://github.com/stdlib-js/stdlib/commit/b9f97793ddf7d6afeb64a6a42c821f9337acb993) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`a478ac6`](https://github.com/stdlib-js/stdlib/commit/a478ac64883bb557ea66c3026f9c112696a0878e) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`790c636`](https://github.com/stdlib-js/stdlib/commit/790c6365997dbc302ef6a312210fc3d74b423da3) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`f182fe8`](https://github.com/stdlib-js/stdlib/commit/f182fe83c16c349237c898796505f80f34c2ec31) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`493ccaf`](https://github.com/stdlib-js/stdlib/commit/493ccaf407a78b7ea088b517a67053e2f7948487) - **test:** rename variable _(by Athan Reines)_
-   [`2a0ea7f`](https://github.com/stdlib-js/stdlib/commit/2a0ea7feb22806685fef9eac8a32d7012dab7adc) - **fix:** use correct package names in package.json _(by Philipp Burckhardt)_
-   [`8c140c1`](https://github.com/stdlib-js/stdlib/commit/8c140c149134fa06a098b8876785a870fdaf6dbd) - **feat:** add `stdev`, `stdevch`, `stdevpn`, `stdevtk`, `stdevwd`, and `stdevyc` to namespace _(by Athan Reines)_
-   [`00aa2c3`](https://github.com/stdlib-js/stdlib/commit/00aa2c3ea08a8c03b6aed11fb2e4063fe3ede82c) - **feat:** add `variance`, `variancech`, `variancepn`, `variancetk`, and `variancewd` to namespace _(by Athan Reines)_
-   [`7e0b97b`](https://github.com/stdlib-js/stdlib/commit/7e0b97b2994d89ca1577175fd2c1f58db011ce6c) - **feat:** add `nanrangeBy` and `rangeBy` to namespace _(by Athan Reines)_
-   [`28f0484`](https://github.com/stdlib-js/stdlib/commit/28f0484189addefe6eda8fef0c56237941e24138) - **feat:** add `nanmskmax`, `nanmskmin`, and `nanmskrange` to namespace _(by Athan Reines)_
-   [`7599ea8`](https://github.com/stdlib-js/stdlib/commit/7599ea833510057ded6f47b9923aaa50364ad25e) - **feat:** add `nanmean`, `nanmeanors`, `nanmeanpn`, and `nanmeanwd` to namespace _(by Athan Reines)_
-   [`7276cf7`](https://github.com/stdlib-js/stdlib/commit/7276cf782ac47f8daae9817a2ce758e479f67bff) - **docs:** fix typo _(by Philipp Burckhardt)_
-   [`69386b4`](https://github.com/stdlib-js/stdlib/commit/69386b4cc0a71b0eaf697c039c103fde940653f3) - **feat:** add `meankbn`, `meankbn2`, `meanors`, `meanpn`, `meanpw`, and `meanwd` to namespace _(by Athan Reines)_
-   [`c26050b`](https://github.com/stdlib-js/stdlib/commit/c26050b5f999f106591434ff1fc6675c892a617b) - **feat:** add `stats/array/stdev` [(#7475)](https://github.com/stdlib-js/stdlib/pull/7475) _(by Gururaj Gurram, Athan Reines)_
-   [`267cac8`](https://github.com/stdlib-js/stdlib/commit/267cac8058eb566a4478642f563a96ea885fc6b3) - **docs:** add missing references and add missing notes _(by Athan Reines)_
-   [`d43d8be`](https://github.com/stdlib-js/stdlib/commit/d43d8be018d9b1fab2253628a24c50422afbad56) - **feat:** add `stats/array/stdevch` [(#7580)](https://github.com/stdlib-js/stdlib/pull/7580) _(by Gururaj Gurram, Athan Reines)_
-   [`bcba300`](https://github.com/stdlib-js/stdlib/commit/bcba3007051b36b929a946fc77aa3e737f0e45fc) - **feat:** add `stats/array/stdevtk` [(#7581)](https://github.com/stdlib-js/stdlib/pull/7581) _(by Gururaj Gurram, Athan Reines)_
-   [`d01ed1d`](https://github.com/stdlib-js/stdlib/commit/d01ed1d6f8d0b25296e5d085b1e1bcf73c03da6d) - **docs:** fix notes _(by Athan Reines)_
-   [`2947a4b`](https://github.com/stdlib-js/stdlib/commit/2947a4b6d7a99f6d9a7c3badb1a89396b8cae00f) - **docs:** add references and fix optional parameter documentation _(by Athan Reines)_
-   [`0dd627d`](https://github.com/stdlib-js/stdlib/commit/0dd627d856996957e2d40ecb64429e18e475fe1b) - **feat:** add `stats/array/stdevwd` [(#7582)](https://github.com/stdlib-js/stdlib/pull/7582) _(by Gururaj Gurram, Athan Reines)_
-   [`97cc0f2`](https://github.com/stdlib-js/stdlib/commit/97cc0f26a74fb2376538bdd44d42f0adab596a2e) - **feat:** add `stats/array/stdevyc` [(#7583)](https://github.com/stdlib-js/stdlib/pull/7583) _(by Gururaj Gurram, Athan Reines)_
-   [`65ce21c`](https://github.com/stdlib-js/stdlib/commit/65ce21c5809bf9ca8f63218a29b4a93a527810df) - **feat:** add `stats/array/stdevpn` [(#7556)](https://github.com/stdlib-js/stdlib/pull/7556) _(by Gururaj Gurram, Athan Reines)_
-   [`acafa46`](https://github.com/stdlib-js/stdlib/commit/acafa46345911839600d0fda232a6ed73b38f582) - **chore:** add missing keywords _(by Philipp Burckhardt)_
-   [`aa87ac7`](https://github.com/stdlib-js/stdlib/commit/aa87ac7c0f5ec929147cfc2d4f4f4dffdb8fc2ce) - **test:** fix test descriptions _(by Philipp Burckhardt)_
-   [`ffbc889`](https://github.com/stdlib-js/stdlib/commit/ffbc88901427ca5ceaf0d4cc557facd4865eba90) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`4075997`](https://github.com/stdlib-js/stdlib/commit/407599734ccf26438febd9e8712fdb7c97cf9bd8) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`3c776ed`](https://github.com/stdlib-js/stdlib/commit/3c776ed5458e453e0fa0135a9b689fc54602af4a) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`5bd5488`](https://github.com/stdlib-js/stdlib/commit/5bd548843a24ec44599e26ac68f15fe70fcf70eb) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`4b0ff12`](https://github.com/stdlib-js/stdlib/commit/4b0ff12bdb163c8e9a70f84703551ac1e1b210c5) - **feat:** add `stats/array/nanrange-by` [(#7564)](https://github.com/stdlib-js/stdlib/pull/7564) _(by Gururaj Gurram, stdlib-bot)_
-   [`ca9889e`](https://github.com/stdlib-js/stdlib/commit/ca9889eb5f37296b267b7ee43439a9a007f583fd) - **docs:** add intros _(by Athan Reines)_
-   [`c87a3f5`](https://github.com/stdlib-js/stdlib/commit/c87a3f551554f1019d20d21175f2293a9e0c3f42) - **feat:** add `stats/array/range-by` [(#7552)](https://github.com/stdlib-js/stdlib/pull/7552) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`f3bab2e`](https://github.com/stdlib-js/stdlib/commit/f3bab2e7582cd325e0ef3ff8db976d43f330e417) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`2e3121e`](https://github.com/stdlib-js/stdlib/commit/2e3121ef5d08bfa8cca4be5ed133e9ec62a8c7a5) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`43282dc`](https://github.com/stdlib-js/stdlib/commit/43282dc04760b5360d32b9c333203230ac149f93) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`e342a38`](https://github.com/stdlib-js/stdlib/commit/e342a388619ab71f5222105ec94c5029e42a4458) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`0ddde83`](https://github.com/stdlib-js/stdlib/commit/0ddde834e00e55c588e91d04f49e89e6ae6839c3) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`ad8dd23`](https://github.com/stdlib-js/stdlib/commit/ad8dd231d796efb1677112b8072caf8fbe1d6f69) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`f51215e`](https://github.com/stdlib-js/stdlib/commit/f51215e31f91fa5843f641deb8bf875ffa313596) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`7088dfa`](https://github.com/stdlib-js/stdlib/commit/7088dfa1cab0860d25b5a0feb649ec572cbc1e98) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`33b006d`](https://github.com/stdlib-js/stdlib/commit/33b006da9166c233b4e423e1da318aa99f56db00) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`f304f03`](https://github.com/stdlib-js/stdlib/commit/f304f0337148d8fefad35cf2a022db107e0eeef0) - **feat:** add `stats/array/variance` [(#7525)](https://github.com/stdlib-js/stdlib/pull/7525) _(by Gururaj Gurram, Athan Reines)_
-   [`c7d89fd`](https://github.com/stdlib-js/stdlib/commit/c7d89fd8cdf7f79f8725dcf3d069d1e7376f79b6) - **feat:** add `stats/array/variancech` [(#7526)](https://github.com/stdlib-js/stdlib/pull/7526) _(by Gururaj Gurram)_
-   [`72f9e40`](https://github.com/stdlib-js/stdlib/commit/72f9e40f4e09c434f777d2ddc1e0ebb80faed109) - **feat:** add `stats/array/variancepn` [(#7484)](https://github.com/stdlib-js/stdlib/pull/7484) _(by Gururaj Gurram, Athan Reines)_
-   [`9ffead9`](https://github.com/stdlib-js/stdlib/commit/9ffead9ad0296f08f24d90f3a766677b6c0f478d) - **feat:** add `stats/array/variancetk` [(#7483)](https://github.com/stdlib-js/stdlib/pull/7483) _(by Gururaj Gurram, Athan Reines)_
-   [`95aed0b`](https://github.com/stdlib-js/stdlib/commit/95aed0b84a41a9eea0cad01833b4dc44285189de) - **docs:** fix description _(by Athan Reines)_
-   [`8bab4a2`](https://github.com/stdlib-js/stdlib/commit/8bab4a2397a58eba888eef94d552a68aa884f76c) - **docs:** fix description _(by Athan Reines)_
-   [`7aa570d`](https://github.com/stdlib-js/stdlib/commit/7aa570dd5d22ef8359fad63fcc4110fe4fd05b38) - **feat:** add `stats/array/variancewd` [(#7485)](https://github.com/stdlib-js/stdlib/pull/7485) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`b135c83`](https://github.com/stdlib-js/stdlib/commit/b135c83aaf95e1a2e03e22ab6f9348284ad300fc) - **docs:** fix typo _(by Athan Reines)_
-   [`1c56b53`](https://github.com/stdlib-js/stdlib/commit/1c56b532d50cb9b37249c16134c446104eb0d312) - **feat:** add `stats/array/nanmskrange` [(#7514)](https://github.com/stdlib-js/stdlib/pull/7514) _(by Gururaj Gurram, Athan Reines)_
-   [`803f30a`](https://github.com/stdlib-js/stdlib/commit/803f30a518a22fb4c01e5d2b82b37afd9f0d567d) - **test:** update import paths _(by Athan Reines)_
-   [`0643fd0`](https://github.com/stdlib-js/stdlib/commit/0643fd07c0eb6f7121779983d576e8bc365bce57) - **feat:** add `stats/array/nanmskmin` [(#7474)](https://github.com/stdlib-js/stdlib/pull/7474) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`fe87ef3`](https://github.com/stdlib-js/stdlib/commit/fe87ef3f1d320867b195765cd1aec7800270e33e) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`88d22d6`](https://github.com/stdlib-js/stdlib/commit/88d22d6c0f3bbb65f3882c784e8b8069785398a5) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`640da92`](https://github.com/stdlib-js/stdlib/commit/640da923ded4442eb8b246847d1ec9ec8a0ed833) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`e97f5eb`](https://github.com/stdlib-js/stdlib/commit/e97f5ebcadbf66ed57e815ddb6fe900720711816) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`7f76a94`](https://github.com/stdlib-js/stdlib/commit/7f76a94c2c2f7af1b97bafe11938ea630c8dbdc5) - **chore:** remove keywords _(by Athan Reines)_
-   [`e9db84c`](https://github.com/stdlib-js/stdlib/commit/e9db84cb4f7cd1ff37610460be44f85bb2b2f102) - **feat:** add `stats/array/nanmeanors` [(#7388)](https://github.com/stdlib-js/stdlib/pull/7388) _(by Gururaj Gurram, stdlib-bot)_
-   [`ca7d8db`](https://github.com/stdlib-js/stdlib/commit/ca7d8db0c967ca8d63def4aa1470fa0d9510988e) - **feat:** add `stats/array/nanmeanwd` [(#7389)](https://github.com/stdlib-js/stdlib/pull/7389) _(by Gururaj Gurram, stdlib-bot)_
-   [`dc47648`](https://github.com/stdlib-js/stdlib/commit/dc476482499638e8c56a512a885e75672ecf198c) - **feat:** add `stats/array/nanmeanpn` [(#7386)](https://github.com/stdlib-js/stdlib/pull/7386) _(by Gururaj Gurram)_
-   [`fba6fde`](https://github.com/stdlib-js/stdlib/commit/fba6fde65ac6c330bfc16ef31b9669198a2f634f) - **feat:** add `stats/array/nanmskmax` [(#7413)](https://github.com/stdlib-js/stdlib/pull/7413) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`a8ecaa2`](https://github.com/stdlib-js/stdlib/commit/a8ecaa202d4fe5be9edd427265914cd44465e4b8) - **feat:** add `stats/array/nanmean` [(#6997)](https://github.com/stdlib-js/stdlib/pull/6997) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`4132ebf`](https://github.com/stdlib-js/stdlib/commit/4132ebfa530c08ce5c00e0545333c1f8042f5d2d) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`3167368`](https://github.com/stdlib-js/stdlib/commit/3167368f2c7f75cf5479cfb5711b6932a178d466) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`80034f7`](https://github.com/stdlib-js/stdlib/commit/80034f76a22401c4b5fbd348c0493499d042d6d6) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`95ea592`](https://github.com/stdlib-js/stdlib/commit/95ea592caa0b9a1119bf963061638823011cd323) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`ac0fabd`](https://github.com/stdlib-js/stdlib/commit/ac0fabd8ad3e04cb2122fd6a09ff06cfb96fc69b) - **feat:** add `stats/array/meanpw` [(#7324)](https://github.com/stdlib-js/stdlib/pull/7324) _(by Gururaj Gurram, stdlib-bot)_
-   [`0efb31b`](https://github.com/stdlib-js/stdlib/commit/0efb31b3c0a60f774b7d036bb5371ca2ca501ea8) - **feat:** add `stats/array/meanors` [(#7322)](https://github.com/stdlib-js/stdlib/pull/7322) _(by Gururaj Gurram, stdlib-bot)_
-   [`673daed`](https://github.com/stdlib-js/stdlib/commit/673daeda69327c54cfbbd1fd64caf62e677c4135) - **feat:** add `stats/array/meanwd` [(#7325)](https://github.com/stdlib-js/stdlib/pull/7325) _(by Gururaj Gurram)_
-   [`dff9fff`](https://github.com/stdlib-js/stdlib/commit/dff9fffb24fef9ea34dac1ca6dd81566ff8d4d04) - **feat:** add `stats/array/meanpn` [(#7323)](https://github.com/stdlib-js/stdlib/pull/7323) _(by Gururaj Gurram, Athan Reines)_
-   [`06df3ac`](https://github.com/stdlib-js/stdlib/commit/06df3ac73aa59460f29237f4d0930e0a99679047) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`f4f0180`](https://github.com/stdlib-js/stdlib/commit/f4f0180796dd425529a5c04a9023358cba8fac01) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`38c6617`](https://github.com/stdlib-js/stdlib/commit/38c6617ae2a0d4daaedb5930780ef2e573d78c0e) - **feat:** add `stats/array/meankbn2` [(#7311)](https://github.com/stdlib-js/stdlib/pull/7311) _(by Gururaj Gurram, stdlib-bot)_
-   [`65a4e0a`](https://github.com/stdlib-js/stdlib/commit/65a4e0a36cb9d4da394524253859a14b6a338b6c) - **feat:** add `stats/array/meankbn` [(#7307)](https://github.com/stdlib-js/stdlib/pull/7307) _(by Gururaj Gurram, stdlib-bot)_
-   [`ffc393b`](https://github.com/stdlib-js/stdlib/commit/ffc393ba0e5270509bc47ebd5350ae77c4a1ef7f) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`22f79a3`](https://github.com/stdlib-js/stdlib/commit/22f79a34bf0ba067ceb9b016b8e1717b265fbb3f) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`c214aad`](https://github.com/stdlib-js/stdlib/commit/c214aad811da884f01942b3cee4b52c04a541adf) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`c313ded`](https://github.com/stdlib-js/stdlib/commit/c313ded7f981c1b180883cfafe1538cb48c10fe1) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`e92388f`](https://github.com/stdlib-js/stdlib/commit/e92388f2e99794eed4be8908a2160e0ad9274321) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`f1f0640`](https://github.com/stdlib-js/stdlib/commit/f1f06404e9a92c29c4ef8461e27f5b63e6a547dc) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`249e681`](https://github.com/stdlib-js/stdlib/commit/249e6814b2cb7f199a766af1ecb4c7f9bcac2542) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`8718b15`](https://github.com/stdlib-js/stdlib/commit/8718b159e8d9083f3ae5d3c254d1e864af65b15c) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`3dad15a`](https://github.com/stdlib-js/stdlib/commit/3dad15a335e8f20c1747ceacbefd6cecefce8c8d) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`3565318`](https://github.com/stdlib-js/stdlib/commit/3565318e3639b3e44890ed15ccd73560d3cac14c) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`8290e90`](https://github.com/stdlib-js/stdlib/commit/8290e903375a2740e5bd11274078d21183d5f1c8) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`955aee8`](https://github.com/stdlib-js/stdlib/commit/955aee86dd40a98dc992ce091f17f0a2c6136b75) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`6aa867f`](https://github.com/stdlib-js/stdlib/commit/6aa867fa03d6d855f7155aa4ebc05f56e035a77e) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`e22fdd7`](https://github.com/stdlib-js/stdlib/commit/e22fdd7fbc032bbfd0ea908aa743bb49111c9b73) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`43d18b4`](https://github.com/stdlib-js/stdlib/commit/43d18b4e771a2fcb6bc6c634641f267587d514e0) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`8853274`](https://github.com/stdlib-js/stdlib/commit/885327441daddf70c02a0ca51925c960993fc4ce) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`2a2c43a`](https://github.com/stdlib-js/stdlib/commit/2a2c43a2ac52709b425d4d53488e186fcb744a50) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`fe07c96`](https://github.com/stdlib-js/stdlib/commit/fe07c963d8c689e0102898f8055b1adb08803cbd) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`1782090`](https://github.com/stdlib-js/stdlib/commit/17820909290d01df1ee44cc370d18e74d76291d9) - **refactor:** update paths _(by Gururaj Gurram)_
-   [`8e82087`](https://github.com/stdlib-js/stdlib/commit/8e820870a43e8b649135a6f664174efc81569de6) - **docs:** update namespace table of contents [(#7261)](https://github.com/stdlib-js/stdlib/pull/7261) _(by stdlib-bot)_
-   [`594c25e`](https://github.com/stdlib-js/stdlib/commit/594c25e8249490ec5ec4260dd905182bf0f4d678) - **feat:** add `nanminabs` to namespace _(by Athan Reines)_
-   [`136ca52`](https://github.com/stdlib-js/stdlib/commit/136ca52ec582b34c3db18aa4518b30913342d200) - **feat:** add `range` to namespace _(by Athan Reines)_
-   [`f79d4cd`](https://github.com/stdlib-js/stdlib/commit/f79d4cdaf435ae70d3ac76ec97ea63c811fa4bee) - **feat:** add `nanminBy` to namespace _(by Athan Reines)_
-   [`3afa57d`](https://github.com/stdlib-js/stdlib/commit/3afa57d69c9ae440a70b6771c9b28b42e657b159) - **feat:** add `stats/array/nanmin-by` [(#7255)](https://github.com/stdlib-js/stdlib/pull/7255) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`6d69679`](https://github.com/stdlib-js/stdlib/commit/6d69679337fc0868346d95612b93c5a0b67f7cea) - **docs:** fix comment _(by Athan Reines)_
-   [`fc0bef7`](https://github.com/stdlib-js/stdlib/commit/fc0bef710be9ff120e59b7ad06969db52b22f248) - **docs:** fix comment _(by Athan Reines)_
-   [`18295bb`](https://github.com/stdlib-js/stdlib/commit/18295bbb486337220e55b4ba94f3f63c7a29e743) - **docs:** fix comment _(by Athan Reines)_
-   [`64699f8`](https://github.com/stdlib-js/stdlib/commit/64699f8a9e131d510c0904e6d1216d787af5236b) - **feat:** add `stats/array/range` [(#6706)](https://github.com/stdlib-js/stdlib/pull/6706) _(by Gururaj Gurram, stdlib-bot)_
-   [`03e5c54`](https://github.com/stdlib-js/stdlib/commit/03e5c54b90e538bee276484281d2e4553d7ec83e) - **docs:** update namespace table of contents [(#7233)](https://github.com/stdlib-js/stdlib/pull/7233) _(by stdlib-bot)_
-   [`223ace2`](https://github.com/stdlib-js/stdlib/commit/223ace2eeeabb389a306d0f7fdc06b08332c1457) - **feat:** add `stats/array/nanminabs` [(#7225)](https://github.com/stdlib-js/stdlib/pull/7225) _(by Gururaj Gurram)_
-   [`6a582d2`](https://github.com/stdlib-js/stdlib/commit/6a582d2d70bb992927c3ff8790dbb06376921f71) - **feat:** add `nanmaxabs` and `nanrange` to namespace _(by Athan Reines)_
-   [`9c7fa03`](https://github.com/stdlib-js/stdlib/commit/9c7fa0344102be742e9a7f100a7d9490d700da41) - **feat:** add `nanmaxBy` to namespace _(by Athan Reines)_
-   [`937d30e`](https://github.com/stdlib-js/stdlib/commit/937d30e922d22d2d1630adb696a423c5f29fffe4) - **feat:** add `stats/array/nanmax-by` [(#7204)](https://github.com/stdlib-js/stdlib/pull/7204) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`eb4a2bd`](https://github.com/stdlib-js/stdlib/commit/eb4a2bd46a96c9d4315bf542d419996716b4ce8e) - **docs:** fix parameter type _(by Athan Reines)_
-   [`e8d54b0`](https://github.com/stdlib-js/stdlib/commit/e8d54b0a5e8188e9583842f606191176c847b5a7) - **docs:** fix parameter type _(by Athan Reines)_
-   [`61acb8f`](https://github.com/stdlib-js/stdlib/commit/61acb8f57954317098c7279713b480217dfeabff) - **docs:** fix parameter type _(by Athan Reines)_
-   [`b3ac7b2`](https://github.com/stdlib-js/stdlib/commit/b3ac7b2586d57556fe367ffb6a51aae824e6b0a3) - **docs:** parameter type _(by Athan Reines)_
-   [`9da485e`](https://github.com/stdlib-js/stdlib/commit/9da485ef4f27ad097efa6a99cc23fd338563fb24) - **refactor:** allow arrays of any dtype _(by Athan Reines)_
-   [`61b019f`](https://github.com/stdlib-js/stdlib/commit/61b019f6e730e0261c5cf1b070895451ba4abffd) - **docs:** fix input type _(by Athan Reines)_
-   [`ee3f5ae`](https://github.com/stdlib-js/stdlib/commit/ee3f5ae5b8c3a4c6522dc9c03972507204814f3f) - **test:** use function declaration _(by Athan Reines)_
-   [`1a721d0`](https://github.com/stdlib-js/stdlib/commit/1a721d05d7e63de943935a09f024d6cf52208e38) - **refactor:** allow arrays of any dtype _(by Athan Reines)_
-   [`f66ef4f`](https://github.com/stdlib-js/stdlib/commit/f66ef4f470b76550b1634371cbaa1a4ab6c54b3b) - **feat:** add `stats/array/nanmaxabs` [(#7172)](https://github.com/stdlib-js/stdlib/pull/7172) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`ec8118b`](https://github.com/stdlib-js/stdlib/commit/ec8118b138efccc2c6440716635b422843f9a184) - **feat:** add `stats/array/nanrange` [(#7178)](https://github.com/stdlib-js/stdlib/pull/7178) _(by Gururaj Gurram)_
-   [`4514170`](https://github.com/stdlib-js/stdlib/commit/4514170ad8cf99fd55fc30804fd1f1d17e11ed7f) - **docs:** update namespace table of contents [(#7162)](https://github.com/stdlib-js/stdlib/pull/7162) _(by stdlib-bot)_
-   [`4905a27`](https://github.com/stdlib-js/stdlib/commit/4905a27a366974bb37b57d26eb238c2713797132) - **feat:** add `minBy` to namespace _(by Athan Reines)_
-   [`5501d03`](https://github.com/stdlib-js/stdlib/commit/5501d03eff68bf9916ae5daff0ce8d8aa1b561b8) - **feat:** add `stats/array/min-by` [(#7155)](https://github.com/stdlib-js/stdlib/pull/7155) _(by Gururaj Gurram, stdlib-bot)_
-   [`e9e996f`](https://github.com/stdlib-js/stdlib/commit/e9e996f3b7b37ebea1332bd7e55af23856b61e6b) - **feat:** add aliases to namespace _(by Athan Reines)_
-   [`3a14e6d`](https://github.com/stdlib-js/stdlib/commit/3a14e6d7972bfa6bae72f1f7f96968e369e9b90c) - **feat:** add `stats/array` namespace _(by Athan Reines)_
-   [`8908678`](https://github.com/stdlib-js/stdlib/commit/8908678437284667ba0c50725224998ed9c58f9c) - **feat:** add `stats/array/max-by` [(#7130)](https://github.com/stdlib-js/stdlib/pull/7130) _(by Gururaj Gurram, Athan Reines, stdlib-bot)_
-   [`2385da4`](https://github.com/stdlib-js/stdlib/commit/2385da4d81efbff565e8ce9ba9bcaaa61b31fb73) - **feat:** add `stats/array/mediansorted` [(#7106)](https://github.com/stdlib-js/stdlib/pull/7106) _(by Gururaj Gurram)_
-   [`7453d19`](https://github.com/stdlib-js/stdlib/commit/7453d1986c3190121cec0a80bea425d814a51e62) - **bench:** fix value generation in `stats/array/*` [(#7117)](https://github.com/stdlib-js/stdlib/pull/7117) _(by Gururaj Gurram)_
-   [`cb3fa68`](https://github.com/stdlib-js/stdlib/commit/cb3fa68c5fad6c21471d7da1f78825f35f8ce41e) - **feat:** add `stats/array/nanmin` [(#6971)](https://github.com/stdlib-js/stdlib/pull/6971) _(by Gururaj Gurram, stdlib-bot)_
-   [`18f3021`](https://github.com/stdlib-js/stdlib/commit/18f30213289be76f6b493139aa4634a990fd5fb5) - **feat:** add `stats/array/mskrange` [(#6990)](https://github.com/stdlib-js/stdlib/pull/6990) _(by Gururaj Gurram)_
-   [`be17e93`](https://github.com/stdlib-js/stdlib/commit/be17e93e426e1700d0cd3ad16a939fb4e7257a73) - **feat:** add `stats/array/mean` [(#6982)](https://github.com/stdlib-js/stdlib/pull/6982) _(by Gururaj Gurram, Athan Reines)_
-   [`20722e9`](https://github.com/stdlib-js/stdlib/commit/20722e90b056895df0597a4a7933661192c6ed13) - **feat:** add `stats/array/mskmin` [(#6963)](https://github.com/stdlib-js/stdlib/pull/6963) _(by Gururaj Gurram)_
-   [`e9b6d47`](https://github.com/stdlib-js/stdlib/commit/e9b6d47ac953663cc012367851e342677ab2d375) - **feat:** add `stats/array/minsorted` [(#6940)](https://github.com/stdlib-js/stdlib/pull/6940) _(by Gururaj Gurram)_
-   [`39a5bf0`](https://github.com/stdlib-js/stdlib/commit/39a5bf0e63a29726ffecfa8b4a621d90b95733b7) - **feat:** add `stats/array/minabs` [(#6910)](https://github.com/stdlib-js/stdlib/pull/6910) _(by Gururaj Gurram)_
-   [`3d9063e`](https://github.com/stdlib-js/stdlib/commit/3d9063e1c739d5740cfaf15727669cba3c7c31b3) - **feat:** add `stats/array/maxsorted` [(#6884)](https://github.com/stdlib-js/stdlib/pull/6884) _(by Gururaj Gurram, Athan Reines)_
-   [`acbc377`](https://github.com/stdlib-js/stdlib/commit/acbc377067de86f0b986b8fdf5bebb664bc824ec) - **feat:** add `stats/array/maxabs` [(#6883)](https://github.com/stdlib-js/stdlib/pull/6883) _(by Gururaj Gurram)_
-   [`f5e0d67`](https://github.com/stdlib-js/stdlib/commit/f5e0d670e1b8d9279b270518b4e85e70cdf8f317) - **feat:** add `stats/array/min` [(#6701)](https://github.com/stdlib-js/stdlib/pull/6701) _(by Gururaj Gurram)_
-   [`e60e690`](https://github.com/stdlib-js/stdlib/commit/e60e6902d0e0d0294c60420b8aca1d37fbc46017) - **feat:** add `stats/array/mskmax` _(by Athan Reines)_
-   [`e532836`](https://github.com/stdlib-js/stdlib/commit/e53283646a28ad1e1e176a61944f9e9b1361c581) - **feat:** add `stats/array/nanmax` _(by Athan Reines)_
-   [`11c00ff`](https://github.com/stdlib-js/stdlib/commit/11c00ffd0eeae29f3137fdc5ddbfb02c45223bf9) - **feat:** add `stats/array/varianceyc` _(by Athan Reines)_
-   [`1e49c99`](https://github.com/stdlib-js/stdlib/commit/1e49c9933665cf4c16ff96b81f3b4058f02be99c) - **feat:** add `stats/array/max` _(by Athan Reines)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 3 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Gururaj Gurram
-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

