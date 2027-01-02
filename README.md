# nimbus-eth1-benchmarks

This repository contains various eth1 import benchmark metrics.

## Running a Benchmark

Benchmarks run on dedicated hosts and are started by the [Benchmark](https://github.com/status-im/nimbus-eth1-benchmarks/actions/workflows/benchmark.yml) workflow. Anyone with write access to this repository can start one from the Actions tab, or with:

```
gh workflow run benchmark.yml -R status-im/nimbus-eth1-benchmarks -f type=short
gh workflow run benchmark.yml -R status-im/nimbus-eth1-benchmarks -f type=short -f commit=<hash> -f force=true
```

Without a commit the next nimbus-eth1 master commit without results is benchmarked. A commit that already has results is only run again with `force`. Each host runs one benchmark at a time, further runs wait in the queue.

The [Benchmark scheduler](https://github.com/status-im/nimbus-eth1-benchmarks/actions/workflows/scheduler.yml) workflow starts a run every hour when master has a commit without results and the host is free. It is enabled per benchmark type through the repository variable `BENCHMARK_SCHEDULE_TYPES`, a JSON list such as `["short", "long"]`.

## Performance Trend

![Benchmark Trend](./assets/benchmark-trend.png)

The last 6 months are shown, [view full history](./assets/benchmark-trend-full.png).

## Latest 5 Short Benchmarks (24 Hour Run)

[View full history](./short-benchmark-history.csv)

| Generated At | Baseline SHA | Contender SHA | Baseline Time | Contender Time | Time Delta |
|--------------|--------------|---------------|---------------|----------------|------------|
| 2027-01-02 02:25:52 | [e8f99ef6](https://github.com/status-im/nimbus-eth1/commit/e8f99ef6) | [ad21a1ef](https://github.com/status-im/nimbus-eth1/compare/e8f99ef6...ad21a1ef) | 6h41m23s | 6h40m34s | -49s, -0.20% |
| 2027-01-01 19:22:48 | [68c368fa](https://github.com/status-im/nimbus-eth1/commit/68c368fa) | [e8f99ef6](https://github.com/status-im/nimbus-eth1/compare/68c368fa...e8f99ef6) | 6h39m0s | 6h41m23s | 2m23s, 0.60% |
| 2027-01-01 12:27:41 | [ef0651fe](https://github.com/status-im/nimbus-eth1/commit/ef0651fe) | [68c368fa](https://github.com/status-im/nimbus-eth1/compare/ef0651fe...68c368fa) | 6h41m45s | 6h39m0s | -2m45s, -0.68% |
| 2027-01-01 05:25:48 | [bc6a72ef](https://github.com/status-im/nimbus-eth1/commit/bc6a72ef) | [ef0651fe](https://github.com/status-im/nimbus-eth1/compare/bc6a72ef...ef0651fe) | 6h37m30s | 6h41m45s | 4m14s, 1.07% |
| 2026-12-31 22:22:53 | [bb8fe8c7](https://github.com/status-im/nimbus-eth1/commit/bb8fe8c7) | [bc6a72ef](https://github.com/status-im/nimbus-eth1/compare/bb8fe8c7...bc6a72ef) | 7h19m17s | 6h37m30s | -41m46s, -9.51% |

## Latest 5 Long Benchmarks (1 Week Run)

[View full history](./long-benchmark-history.csv)

| Generated At | Baseline SHA | Contender SHA | Baseline Time | Contender Time | Time Delta |
|--------------|--------------|---------------|---------------|----------------|------------|
| 2026-12-26 12:26:04 | [084bc452](https://github.com/status-im/nimbus-eth1/commit/084bc452) | [65ccf647](https://github.com/status-im/nimbus-eth1/compare/084bc452...65ccf647) | 89h42m59s | 92h4m55s | 2h21m56s, 2.64% |
| 2026-12-22 18:26:05 | [5c911479](https://github.com/status-im/nimbus-eth1/commit/5c911479) | [084bc452](https://github.com/status-im/nimbus-eth1/compare/5c911479...084bc452) | 88h29m55s | 89h42m59s | 1h13m3s, 1.38% |
| 2026-12-19 01:24:07 | [9a02cfd4](https://github.com/status-im/nimbus-eth1/commit/9a02cfd4) | [5c911479](https://github.com/status-im/nimbus-eth1/compare/9a02cfd4...5c911479) | 89h11m48s | 88h29m55s | -41m52s, -0.78% |
| 2026-12-15 07:30:26 | [4732b693](https://github.com/status-im/nimbus-eth1/commit/4732b693) | [9a02cfd4](https://github.com/status-im/nimbus-eth1/compare/4732b693...9a02cfd4) | 89h21m21s | 89h11m48s | -9m32s, -0.18% |
| 2026-12-03 06:46:56 | [4d2e892a](https://github.com/status-im/nimbus-eth1/commit/4d2e892a) | [4732b693](https://github.com/status-im/nimbus-eth1/compare/4d2e892a...4732b693) | 89h17m49s | 89h21m21s | 3m31s, 0.07% |

## Performance Changes >1%

All commits with performance changes greater than 1%, sorted chronologically (most recent first). [View regressions](./regressions.csv) | [View improvements](./improvements.csv)

| Generated At | Baseline SHA | Contender SHA | Baseline Time | Contender Time | Time Delta |
|--------------|--------------|---------------|---------------|----------------|------------|
| 2027-01-01 05:25:48 | [bc6a72ef](https://github.com/status-im/nimbus-eth1/commit/bc6a72ef) | [ef0651fe](https://github.com/status-im/nimbus-eth1/compare/bc6a72ef...ef0651fe) | 6h37m30s | 6h41m45s | 4m14s, 1.07% |
| 2026-12-31 22:22:53 | [bb8fe8c7](https://github.com/status-im/nimbus-eth1/commit/bb8fe8c7) | [bc6a72ef](https://github.com/status-im/nimbus-eth1/compare/bb8fe8c7...bc6a72ef) | 7h19m17s | 6h37m30s | -41m46s, -9.51% |
| 2026-12-26 12:26:04 | [084bc452](https://github.com/status-im/nimbus-eth1/commit/084bc452) | [65ccf647](https://github.com/status-im/nimbus-eth1/compare/084bc452...65ccf647) | 89h42m59s | 92h4m55s | 2h21m56s, 2.64% |
| 2026-12-25 22:22:52 | [0ec3c525](https://github.com/status-im/nimbus-eth1/commit/0ec3c525) | [0f1e2a0f](https://github.com/status-im/nimbus-eth1/compare/0ec3c525...0f1e2a0f) | 6h49m52s | 7h19m1s | 29m9s, 7.11% |
| 2026-12-22 18:26:05 | [5c911479](https://github.com/status-im/nimbus-eth1/commit/5c911479) | [084bc452](https://github.com/status-im/nimbus-eth1/compare/5c911479...084bc452) | 88h29m55s | 89h42m59s | 1h13m3s, 1.38% |
| 2026-12-18 06:30:55 | [36a19212](https://github.com/status-im/nimbus-eth1/commit/36a19212) | [61ee072f](https://github.com/status-im/nimbus-eth1/compare/36a19212...61ee072f) | 6h46m51s | 6h56m38s | 9m47s, 2.40% |
| 2026-12-17 16:23:46 | [05153f98](https://github.com/status-im/nimbus-eth1/commit/05153f98) | [a6ebd0b8](https://github.com/status-im/nimbus-eth1/compare/05153f98...a6ebd0b8) | 6h50m55s | 6h45m20s | -5m34s, -1.36% |
| 2026-12-17 08:25:20 | [9397a273](https://github.com/status-im/nimbus-eth1/commit/9397a273) | [05153f98](https://github.com/status-im/nimbus-eth1/compare/9397a273...05153f98) | 6h44m26s | 6h50m55s | 6m28s, 1.60% |
| 2026-12-16 10:23:00 | [0f91b47e](https://github.com/status-im/nimbus-eth1/commit/0f91b47e) | [d5b4a1ce](https://github.com/status-im/nimbus-eth1/compare/0f91b47e...d5b4a1ce) | 6h57m5s | 6h45m17s | -11m48s, -2.83% |
| 2026-12-16 02:24:08 | [d01eb893](https://github.com/status-im/nimbus-eth1/commit/d01eb893) | [0f91b47e](https://github.com/status-im/nimbus-eth1/compare/d01eb893...0f91b47e) | 6h47m46s | 6h57m5s | 9m18s, 2.28% |
| 2026-12-12 23:24:15 | [a48ab350](https://github.com/status-im/nimbus-eth1/commit/a48ab350) | [78e335c5](https://github.com/status-im/nimbus-eth1/compare/a48ab350...78e335c5) | 6h52m36s | 6h46m7s | -6m28s, -1.57% |
| 2026-12-12 15:24:59 | [b0561af6](https://github.com/status-im/nimbus-eth1/commit/b0561af6) | [a48ab350](https://github.com/status-im/nimbus-eth1/compare/b0561af6...a48ab350) | 6h47m39s | 6h52m36s | 4m56s, 1.21% |
| 2026-12-10 22:26:22 | [66c3dcc1](https://github.com/status-im/nimbus-eth1/commit/66c3dcc1) | [f030e945](https://github.com/status-im/nimbus-eth1/compare/66c3dcc1...f030e945) | 6h48m31s | 6h53m10s | 4m38s, 1.14% |
| 2026-12-09 06:41:57 | [df983b4e](https://github.com/status-im/nimbus-eth1/commit/df983b4e) | [f0e8fa6e](https://github.com/status-im/nimbus-eth1/compare/df983b4e...f0e8fa6e) | 6h48m41s | 6h53m38s | 4m57s, 1.21% |
| 2026-12-08 23:23:05 | [f55715c9](https://github.com/status-im/nimbus-eth1/commit/f55715c9) | [df983b4e](https://github.com/status-im/nimbus-eth1/compare/f55715c9...df983b4e) | 6h55m43s | 6h48m41s | -7m2s, -1.69% |
| 2026-12-07 22:23:36 | [759e0956](https://github.com/status-im/nimbus-eth1/commit/759e0956) | [074521fe](https://github.com/status-im/nimbus-eth1/compare/759e0956...074521fe) | 7h5m36s | 6h56m4s | -9m32s, -2.24% |
| 2026-12-07 06:44:48 | [3de741ca](https://github.com/status-im/nimbus-eth1/commit/3de741ca) | [60ea058c](https://github.com/status-im/nimbus-eth1/compare/3de741ca...60ea058c) | 7h4m10s | 7h9m7s | 4m57s, 1.17% |
| 2026-12-05 14:23:02 | [36e39439](https://github.com/status-im/nimbus-eth1/commit/36e39439) | [434cf3e6](https://github.com/status-im/nimbus-eth1/compare/36e39439...434cf3e6) | 7h7m2s | 7h2m6s | -4m55s, -1.16% |
| 2026-12-03 14:31:09 | [b9e47624](https://github.com/status-im/nimbus-eth1/commit/b9e47624) | [5f02ee27](https://github.com/status-im/nimbus-eth1/compare/b9e47624...5f02ee27) | 7h11m59s | 7h5m48s | -6m11s, -1.43% |
| 2026-12-02 07:36:17 | [22f5cdc2](https://github.com/status-im/nimbus-eth1/commit/22f5cdc2) | [87dcde6c](https://github.com/status-im/nimbus-eth1/compare/22f5cdc2...87dcde6c) | 7h12m1s | 7h4m59s | -7m2s, -1.63% |
| 2026-12-01 23:26:20 | [511b0d65](https://github.com/status-im/nimbus-eth1/commit/511b0d65) | [22f5cdc2](https://github.com/status-im/nimbus-eth1/compare/511b0d65...22f5cdc2) | 7h6m38s | 7h12m1s | 5m23s, 1.26% |
| 2026-12-01 07:36:24 | [c9595b08](https://github.com/status-im/nimbus-eth1/commit/c9595b08) | [d1a18450](https://github.com/status-im/nimbus-eth1/compare/c9595b08...d1a18450) | 7h26m44s | 7h10m30s | -16m14s, -3.63% |
| 2026-11-28 23:23:18 | [150ffaa1](https://github.com/status-im/nimbus-eth1/commit/150ffaa1) | [4d2e892a](https://github.com/status-im/nimbus-eth1/compare/150ffaa1...4d2e892a) | 88h6m36s | 89h17m49s | 1h11m12s, 1.35% |
| 2026-11-28 16:50:20 | [5653c88e](https://github.com/status-im/nimbus-eth1/commit/5653c88e) | [5653c88e](https://github.com/status-im/nimbus-eth1/commit/5653c88e) | 7h48m3s | 7h34m44s | -13m18s, -2.84% |
| 2026-11-25 13:16:36 | [8e8f7cbb](https://github.com/status-im/nimbus-eth1/commit/8e8f7cbb) | [6942d6f6](https://github.com/status-im/nimbus-eth1/compare/8e8f7cbb...6942d6f6) | 7h37m31s | 7h45m20s | 7m48s, 1.71% |
| 2026-11-25 06:34:39 | [1bf5ca30](https://github.com/status-im/nimbus-eth1/commit/1bf5ca30) | [150ffaa1](https://github.com/status-im/nimbus-eth1/compare/1bf5ca30...150ffaa1) | 89h12m4s | 88h6m36s | -1h5m28s, -1.22% |
| 2026-11-10 02:34:51 | [1bdd9f22](https://github.com/status-im/nimbus-eth1/commit/1bdd9f22) | [8e8f7cbb](https://github.com/status-im/nimbus-eth1/compare/1bdd9f22...8e8f7cbb) | 7h43m38s | 7h37m31s | -6m6s, -1.32% |
| 2026-11-03 13:10:19 | [2c8eabf1](https://github.com/status-im/nimbus-eth1/commit/2c8eabf1) | [45260d2c](https://github.com/status-im/nimbus-eth1/compare/2c8eabf1...45260d2c) | 7h53m12s | 7h40m57s | -12m14s, -2.59% |
| 2026-11-03 05:05:45 | [4df52efd](https://github.com/status-im/nimbus-eth1/commit/4df52efd) | [2c8eabf1](https://github.com/status-im/nimbus-eth1/compare/4df52efd...2c8eabf1) | 7h36m40s | 7h53m12s | 16m31s, 3.62% |
| 2026-10-30 15:04:59 | [9c62723e](https://github.com/status-im/nimbus-eth1/commit/9c62723e) | [ba252ab6](https://github.com/status-im/nimbus-eth1/compare/9c62723e...ba252ab6) | 7h42m26s | 7h37m39s | -4m47s, -1.03% |
| 2026-10-06 11:30:43 | [36e75fb4](https://github.com/status-im/nimbus-eth1/commit/36e75fb4) | [f34bed59](https://github.com/status-im/nimbus-eth1/compare/36e75fb4...f34bed59) | 7h27m41s | 7h40m2s | 12m20s, 2.76% |
| 2026-10-03 01:33:30 | [64d73d88c](https://github.com/status-im/nimbus-eth1/commit/64d73d88c) | [5948269c](https://github.com/status-im/nimbus-eth1/compare/64d73d88c...5948269c) | 9h16m52s | 7h42m54s | -1h33m57s, -16.87% |
| 2026-10-02 16:08:22 | [fa681ae5](https://github.com/status-im/nimbus-eth1/commit/fa681ae5) | [7d8bd287](https://github.com/status-im/nimbus-eth1/compare/fa681ae5...7d8bd287) | 7h40m59s | 7h35m7s | -5m52s, -1.27% |
| 2026-09-30 09:04:12 | [17d6de7b](https://github.com/status-im/nimbus-eth1/commit/17d6de7b) | [ceccea71](https://github.com/status-im/nimbus-eth1/compare/17d6de7b...ceccea71) | 8h55m28s | 7h43m14s | -1h12m14s, -13.49% |
| 2026-09-29 09:39:45 | [d3a00ebf](https://github.com/status-im/nimbus-eth1/commit/d3a00ebf) | [705f4d9a](https://github.com/status-im/nimbus-eth1/compare/d3a00ebf...705f4d9a) | 8h54m11s | 7h48m35s | -1h5m35s, -12.28% |
| 2026-09-27 14:19:33 | [1f55f68a](https://github.com/status-im/nimbus-eth1/commit/1f55f68a) | [4504661d](https://github.com/status-im/nimbus-eth1/compare/1f55f68a...4504661d) | 7h40m3s | 7h44m50s | 4m46s, 1.04% |
| 2026-09-25 07:23:13 | [5f52bd29](https://github.com/status-im/nimbus-eth1/commit/5f52bd29) | [88794416](https://github.com/status-im/nimbus-eth1/compare/5f52bd29...88794416) | 7h49m39s | 7h44m40s | -4m59s, -1.06% |
| 2026-09-23 15:31:11 | [c383ada5](https://github.com/status-im/nimbus-eth1/commit/c383ada5) | [2f0ae87c](https://github.com/status-im/nimbus-eth1/compare/c383ada5...2f0ae87c) | 7h35m20s | 7h46m47s | 11m26s, 2.51% |
| 2026-09-21 19:13:45 | [3a36e9ae](https://github.com/status-im/nimbus-eth1/commit/3a36e9ae) | [8370dde1](https://github.com/status-im/nimbus-eth1/compare/3a36e9ae...8370dde1) | 7h36m1s | 7h31m26s | -4m35s, -1.01% |
| 2026-09-20 13:56:25 | [7b822c84f](https://github.com/status-im/nimbus-eth1/commit/7b822c84f) | [3a36e9ae](https://github.com/status-im/nimbus-eth1/compare/7b822c84f...3a36e9ae) | 9h32m42s | 7h36m1s | -1h56m40s, -20.37% |
| 2026-09-19 23:33:38 | [7cd9269f](https://github.com/status-im/nimbus-eth1/commit/7cd9269f) | [3829d3f1](https://github.com/status-im/nimbus-eth1/compare/7cd9269f...3829d3f1) | 7h29m8s | 7h35m47s | 6m38s, 1.48% |
| 2026-09-19 15:11:03 | [79139c68](https://github.com/status-im/nimbus-eth1/commit/79139c68) | [7cd9269f](https://github.com/status-im/nimbus-eth1/compare/79139c68...7cd9269f) | 8h21m57s | 7h29m8s | -52m48s, -10.52% |
| 2026-09-17 12:13:27 | [b49be5d6](https://github.com/status-im/nimbus-eth1/commit/b49be5d6) | [61d79b62](https://github.com/status-im/nimbus-eth1/compare/b49be5d6...61d79b62) | 8h9m11s | 7h30m5s | -39m5s, -7.99% |
| 2026-09-15 10:28:02 | [54db56ee4](https://github.com/status-im/nimbus-eth1/commit/54db56ee4) | [0d06e05a](https://github.com/status-im/nimbus-eth1/compare/54db56ee4...0d06e05a) | 9h7m57s | 7h31m14s | -1h36m42s, -17.65% |
| 2026-09-04 19:25:34 | [4e225c61](https://github.com/status-im/nimbus-eth1/commit/4e225c61) | [7828c962](https://github.com/status-im/nimbus-eth1/compare/4e225c61...7828c962) | 7h35m59s | 7h29m9s | -6m50s, -1.50% |
| 2026-09-04 11:38:25 | [868cbb2a](https://github.com/status-im/nimbus-eth1/commit/868cbb2a) | [4e225c61](https://github.com/status-im/nimbus-eth1/compare/868cbb2a...4e225c61) | 7h31m15s | 7h35m59s | 4m43s, 1.05% |
| 2026-09-03 19:32:19 | [6ec23f22](https://github.com/status-im/nimbus-eth1/commit/6ec23f22) | [16325161](https://github.com/status-im/nimbus-eth1/compare/6ec23f22...16325161) | 96h26m12s | 88h21m8s | -8h5m3s, -8.38% |
| 2026-08-30 22:50:45 | [eb14e37c](https://github.com/status-im/nimbus-eth1/commit/eb14e37c) | [ac06dbf4](https://github.com/status-im/nimbus-eth1/compare/eb14e37c...ac06dbf4) | 7h49m16s | 7h35m0s | -14m15s, -3.04% |
| 2026-08-22 18:48:40 | [8d3b8eea](https://github.com/status-im/nimbus-eth1/commit/8d3b8eea) | [1ec00066](https://github.com/status-im/nimbus-eth1/compare/8d3b8eea...1ec00066) | 97h36m50s | 95h39m8s | -1h57m41s, -2.01% |
| 2026-08-21 11:32:33 | [6648ce1b](https://github.com/status-im/nimbus-eth1/commit/6648ce1b) | [cde53ac2](https://github.com/status-im/nimbus-eth1/compare/6648ce1b...cde53ac2) | 8h1m47s | 7h55m44s | -6m3s, -1.26% |
| 2026-08-19 09:54:05 | [038d6d77](https://github.com/status-im/nimbus-eth1/commit/038d6d77) | [15045803](https://github.com/status-im/nimbus-eth1/compare/038d6d77...15045803) | 8h18m56s | 8h0m9s | -18m46s, -3.76% |
| 2026-07-29 10:43:47 | [de8585cb](https://github.com/status-im/nimbus-eth1/commit/de8585cb) | [1ae79dc6](https://github.com/status-im/nimbus-eth1/compare/de8585cb...1ae79dc6) | 98h38m41s | 96h51m21s | -1h47m19s, -1.81% |
| 2026-07-25 07:55:09 | [2077499e](https://github.com/status-im/nimbus-eth1/commit/2077499e) | [de8585cb](https://github.com/status-im/nimbus-eth1/compare/2077499e...de8585cb) | 96h48m32s | 98h38m41s | 1h50m9s, 1.90% |
| 2026-07-21 12:06:08 | [1ec4bf39](https://github.com/status-im/nimbus-eth1/commit/1ec4bf39) | [68ed6fae](https://github.com/status-im/nimbus-eth1/compare/1ec4bf39...68ed6fae) | 8h4m36s | 7h59m40s | -4m55s, -1.02% |
| 2026-07-20 19:27:08 | [5a6dfb3f](https://github.com/status-im/nimbus-eth1/commit/5a6dfb3f) | [8c1f1d82](https://github.com/status-im/nimbus-eth1/compare/5a6dfb3f...8c1f1d82) | 8h1m59s | 8h8m11s | 6m12s, 1.29% |
| 2026-07-02 10:13:33 | [12ecb5b7](https://github.com/status-im/nimbus-eth1/commit/12ecb5b7) | [3bce4875](https://github.com/status-im/nimbus-eth1/compare/12ecb5b7...3bce4875) | 8h3m2s | 8h8m17s | 5m14s, 1.08% |
| 2026-06-28 14:45:44 | [0501ff1e](https://github.com/status-im/nimbus-eth1/commit/0501ff1e) | [128bba02](https://github.com/status-im/nimbus-eth1/compare/0501ff1e...128bba02) | 8h20m55s | 8h5m52s | -15m2s, -3.00% |
| 2026-06-22 14:11:06 | [57333937](https://github.com/status-im/nimbus-eth1/commit/57333937) | [3282e07a](https://github.com/status-im/nimbus-eth1/compare/57333937...3282e07a) | 8h7m49s | 8h21m1s | 13m11s, 2.70% |
| 2026-06-22 05:50:14 | [0723b817](https://github.com/status-im/nimbus-eth1/commit/0723b817) | [57333937](https://github.com/status-im/nimbus-eth1/compare/0723b817...57333937) | 8h14m34s | 8h7m49s | -6m45s, -1.37% |
| 2026-06-15 12:23:06 | [f6b15a44](https://github.com/status-im/nimbus-eth1/commit/f6b15a44) | [b34e6be8](https://github.com/status-im/nimbus-eth1/compare/f6b15a44...b34e6be8) | 8h2m20s | 8h17m6s | 14m46s, 3.06% |
| 2026-06-15 04:06:48 | [5d020b01](https://github.com/status-im/nimbus-eth1/commit/5d020b01) | [f6b15a44](https://github.com/status-im/nimbus-eth1/compare/5d020b01...f6b15a44) | 8h16m0s | 8h2m20s | -13m40s, -2.76% |
| 2026-06-10 12:09:59 | [ecf67fe9](https://github.com/status-im/nimbus-eth1/commit/ecf67fe9) | [dcc18fbc](https://github.com/status-im/nimbus-eth1/compare/ecf67fe9...dcc18fbc) | 96h5m9s | 97h16m25s | 1h11m15s, 1.24% |
| 2026-06-08 10:05:13 | [9f80f991](https://github.com/status-im/nimbus-eth1/commit/9f80f991) | [b83fb394](https://github.com/status-im/nimbus-eth1/compare/9f80f991...b83fb394) | 8h9m18s | 8h17m19s | 8m1s, 1.64% |
| 2026-06-08 01:40:48 | [853e182e](https://github.com/status-im/nimbus-eth1/commit/853e182e) | [9f80f991](https://github.com/status-im/nimbus-eth1/compare/853e182e...9f80f991) | 8h16m35s | 8h9m18s | -7m16s, -1.46% |
| 2026-06-06 11:54:21 | [13954e24](https://github.com/status-im/nimbus-eth1/commit/13954e24) | [ecf67fe9](https://github.com/status-im/nimbus-eth1/compare/13954e24...ecf67fe9) | 98h6m18s | 96h5m9s | -2h1m8s, -2.06% |
| 2026-06-05 22:37:43 | [50b06f83](https://github.com/status-im/nimbus-eth1/commit/50b06f83) | [8cc94ca8](https://github.com/status-im/nimbus-eth1/compare/50b06f83...8cc94ca8) | 8h22m1s | 8h16m14s | -5m47s, -1.15% |
| 2026-06-02 09:37:14 | [eae763d5](https://github.com/status-im/nimbus-eth1/commit/eae763d5) | [13954e24](https://github.com/status-im/nimbus-eth1/compare/eae763d5...13954e24) | 96h23m14s | 98h6m18s | 1h43m4s, 1.78% |
| 2026-06-01 16:09:20 | [4078a409](https://github.com/status-im/nimbus-eth1/commit/4078a409) | [46614cd5](https://github.com/status-im/nimbus-eth1/compare/4078a409...46614cd5) | 8h10m8s | 8h16m39s | 6m31s, 1.33% |
| 2026-06-01 07:44:06 | [1f8c945c](https://github.com/status-im/nimbus-eth1/commit/1f8c945c) | [4078a409](https://github.com/status-im/nimbus-eth1/compare/1f8c945c...4078a409) | 8h16m32s | 8h10m8s | -6m23s, -1.29% |
| 2026-05-29 09:03:13 | [ec19ebe3](https://github.com/status-im/nimbus-eth1/commit/ec19ebe3) | [eae763d5](https://github.com/status-im/nimbus-eth1/compare/ec19ebe3...eae763d5) | 97h41m30s | 96h23m14s | -1h18m16s, -1.34% |
| 2026-05-25 12:28:52 | [2a5a0f57](https://github.com/status-im/nimbus-eth1/commit/2a5a0f57) | [827cfb32](https://github.com/status-im/nimbus-eth1/compare/2a5a0f57...827cfb32) | 8h13m22s | 8h23m11s | 9m49s, 1.99% |
| 2026-05-25 04:01:36 | [54deb43d](https://github.com/status-im/nimbus-eth1/commit/54deb43d) | [2a5a0f57](https://github.com/status-im/nimbus-eth1/compare/54deb43d...2a5a0f57) | 8h21m9s | 8h13m22s | -7m46s, -1.55% |
| 2026-05-21 22:36:13 | [9813e617](https://github.com/status-im/nimbus-eth1/commit/9813e617) | [8404c53f](https://github.com/status-im/nimbus-eth1/compare/9813e617...8404c53f) | 8h26m25s | 8h20m10s | -6m15s, -1.23% |
| 2026-05-21 13:54:35 | [f7069752](https://github.com/status-im/nimbus-eth1/commit/f7069752) | [9813e617](https://github.com/status-im/nimbus-eth1/compare/f7069752...9813e617) | 8h20m28s | 8h26m25s | 5m56s, 1.19% |
| 2026-05-21 05:18:18 | [166d9dc7](https://github.com/status-im/nimbus-eth1/commit/166d9dc7) | [c647c3c3](https://github.com/status-im/nimbus-eth1/compare/166d9dc7...c647c3c3) | 96h28m46s | 97h42m2s | 1h13m15s, 1.27% |
| 2026-05-20 20:43:24 | [e9618a43](https://github.com/status-im/nimbus-eth1/commit/e9618a43) | [acf7c565](https://github.com/status-im/nimbus-eth1/compare/e9618a43...acf7c565) | 8h27m34s | 8h20m16s | -7m18s, -1.44% |
| 2026-05-20 12:00:41 | [9bf3f78f](https://github.com/status-im/nimbus-eth1/commit/9bf3f78f) | [e9618a43](https://github.com/status-im/nimbus-eth1/compare/9bf3f78f...e9618a43) | 8h18m32s | 8h27m34s | 9m2s, 1.81% |
| 2026-05-18 16:57:22 | [c45eeb0b](https://github.com/status-im/nimbus-eth1/commit/c45eeb0b) | [cae55416](https://github.com/status-im/nimbus-eth1/compare/c45eeb0b...cae55416) | 8h13m50s | 8h25m18s | 11m28s, 2.32% |
| 2026-05-17 23:59:48 | [d1938e79](https://github.com/status-im/nimbus-eth1/commit/d1938e79) | [daad4792](https://github.com/status-im/nimbus-eth1/compare/d1938e79...daad4792) | 8h24m0s | 8h13m16s | -10m43s, -2.13% |
| 2026-05-17 04:37:38 | [0946ffb3](https://github.com/status-im/nimbus-eth1/commit/0946ffb3) | [166d9dc7](https://github.com/status-im/nimbus-eth1/compare/0946ffb3...166d9dc7) | 98h22m29s | 96h28m46s | -1h53m43s, -1.93% |
| 2026-05-16 04:46:04 | [a38a895f](https://github.com/status-im/nimbus-eth1/commit/a38a895f) | [a98e14c6](https://github.com/status-im/nimbus-eth1/compare/a38a895f...a98e14c6) | 8h19m1s | 8h25m44s | 6m42s, 1.35% |
| 2026-05-13 02:04:15 | [8c5b5975](https://github.com/status-im/nimbus-eth1/commit/8c5b5975) | [0946ffb3](https://github.com/status-im/nimbus-eth1/compare/8c5b5975...0946ffb3) | 95h52m44s | 98h22m29s | 2h29m45s, 2.60% |
| 2026-05-11 12:41:01 | [8486b84e](https://github.com/status-im/nimbus-eth1/commit/8486b84e) | [476bace0](https://github.com/status-im/nimbus-eth1/compare/8486b84e...476bace0) | 8h10m35s | 8h23m17s | 12m41s, 2.59% |
| 2026-05-11 04:15:33 | [e90b071b](https://github.com/status-im/nimbus-eth1/commit/e90b071b) | [8486b84e](https://github.com/status-im/nimbus-eth1/compare/e90b071b...8486b84e) | 8h22m40s | 8h10m35s | -12m4s, -2.40% |
| 2026-05-09 02:00:47 | [a48162c2](https://github.com/status-im/nimbus-eth1/commit/a48162c2) | [8c5b5975](https://github.com/status-im/nimbus-eth1/compare/a48162c2...8c5b5975) | 98h14m19s | 95h52m44s | -2h21m34s, -2.40% |
| 2026-05-04 23:35:34 | [2ea90ab0](https://github.com/status-im/nimbus-eth1/commit/2ea90ab0) | [a48162c2](https://github.com/status-im/nimbus-eth1/compare/2ea90ab0...a48162c2) | 96h56m28s | 98h14m19s | 1h17m50s, 1.34% |
| 2026-05-04 17:00:55 | [08a7361b](https://github.com/status-im/nimbus-eth1/commit/08a7361b) | [d70f65d4](https://github.com/status-im/nimbus-eth1/compare/08a7361b...d70f65d4) | 8h13m30s | 8h21m42s | 8m11s, 1.66% |
| 2026-05-03 15:24:10 | [a6cee191](https://github.com/status-im/nimbus-eth1/commit/a6cee191) | [3f846747](https://github.com/status-im/nimbus-eth1/compare/a6cee191...3f846747) | 8h29m13s | 8h20m44s | -8m29s, -1.67% |
| 2026-05-03 06:39:24 | [fa3b3623](https://github.com/status-im/nimbus-eth1/commit/fa3b3623) | [a6cee191](https://github.com/status-im/nimbus-eth1/compare/fa3b3623...a6cee191) | 8h23m48s | 8h29m13s | 5m25s, 1.08% |
| 2026-04-28 14:30:48 | [ba4b231a](https://github.com/status-im/nimbus-eth1/commit/ba4b231a) | [d4039024](https://github.com/status-im/nimbus-eth1/compare/ba4b231a...d4039024) | 8h5m28s | 8h20m38s | 15m10s, 3.13% |
| 2026-04-20 14:37:19 | [2e139eab](https://github.com/status-im/nimbus-eth1/commit/2e139eab) | [6e359203](https://github.com/status-im/nimbus-eth1/compare/2e139eab...6e359203) | 7h50m16s | 8h8m6s | 17m50s, 3.79% |
| 2026-04-20 06:33:03 | [5aba1252](https://github.com/status-im/nimbus-eth1/commit/5aba1252) | [2e139eab](https://github.com/status-im/nimbus-eth1/compare/5aba1252...2e139eab) | 8h0m35s | 7h50m16s | -10m19s, -2.15% |
| 2026-04-17 20:40:07 | [c764db42](https://github.com/status-im/nimbus-eth1/commit/c764db42) | [eca2d6df](https://github.com/status-im/nimbus-eth1/compare/c764db42...eca2d6df) | 8h4m28s | 7h59m28s | -4m59s, -1.03% |
| 2026-04-15 18:44:45 | [1c53a790](https://github.com/status-im/nimbus-eth1/commit/1c53a790) | [0545be13](https://github.com/status-im/nimbus-eth1/compare/1c53a790...0545be13) | 8h11m24s | 8h4m9s | -7m15s, -1.48% |
| 2026-04-14 13:47:24 | [5286def0](https://github.com/status-im/nimbus-eth1/commit/5286def0) | [bbefd408](https://github.com/status-im/nimbus-eth1/compare/5286def0...bbefd408) | 96h23m43s | 98h2m3s | 1h38m19s, 1.70% |
| 2026-04-13 15:58:27 | [f3a9edb3](https://github.com/status-im/nimbus-eth1/commit/f3a9edb3) | [c3c0afd3](https://github.com/status-im/nimbus-eth1/compare/f3a9edb3...c3c0afd3) | 8h7m11s | 8h15m26s | 8m15s, 1.70% |
| 2026-04-12 23:14:38 | [873e6eb5](https://github.com/status-im/nimbus-eth1/commit/873e6eb5) | [2c0e2989](https://github.com/status-im/nimbus-eth1/compare/873e6eb5...2c0e2989) | 8h16m3s | 8h8m30s | -7m33s, -1.52% |
| 2026-04-12 14:44:28 | [a7868358](https://github.com/status-im/nimbus-eth1/commit/a7868358) | [873e6eb5](https://github.com/status-im/nimbus-eth1/compare/a7868358...873e6eb5) | 8h10m26s | 8h16m3s | 5m37s, 1.15% |
| 2026-04-11 21:52:41 | [e6a7039f](https://github.com/status-im/nimbus-eth1/commit/e6a7039f) | [6c0f46d0](https://github.com/status-im/nimbus-eth1/compare/e6a7039f...6c0f46d0) | 9h30m47s | 8h12m48s | -1h17m58s, -13.66% |
| 2026-04-11 12:09:19 | [67318ec5](https://github.com/status-im/nimbus-eth1/commit/67318ec5) | [e6a7039f](https://github.com/status-im/nimbus-eth1/compare/67318ec5...e6a7039f) | 9h24m2s | 9h30m47s | 6m45s, 1.20% |
| 2026-04-10 13:12:48 | [71959d49](https://github.com/status-im/nimbus-eth1/commit/71959d49) | [5286def0](https://github.com/status-im/nimbus-eth1/compare/71959d49...5286def0) | 98h11m35s | 96h23m43s | -1h47m51s, -1.83% |
| 2026-04-08 16:30:17 | [70e46ace](https://github.com/status-im/nimbus-eth1/commit/70e46ace) | [71622bd4](https://github.com/status-im/nimbus-eth1/compare/70e46ace...71622bd4) | 8h15m24s | 9h29m45s | 1h14m20s, 15.01% |
| 2026-04-06 13:46:58 | [ff8c1e24](https://github.com/status-im/nimbus-eth1/commit/ff8c1e24) | [ac8a9487](https://github.com/status-im/nimbus-eth1/compare/ff8c1e24...ac8a9487) | 8h17m37s | 8h11m18s | -6m19s, -1.27% |
| 2026-02-24 13:41:55 | [c2f98ddf](https://github.com/status-im/nimbus-eth1/commit/c2f98ddf) | [3c068702](https://github.com/status-im/nimbus-eth1/compare/c2f98ddf...3c068702) | 8h16m53s | 8h11m34s | -5m18s, -1.07% |
| 2026-02-23 12:03:22 | [204c69ab](https://github.com/status-im/nimbus-eth1/commit/204c69ab) | [b8fb8a4f](https://github.com/status-im/nimbus-eth1/compare/204c69ab...b8fb8a4f) | 8h10m3s | 8h19m39s | 9m36s, 1.96% |
| 2026-02-23 03:39:53 | [831663a2](https://github.com/status-im/nimbus-eth1/commit/831663a2) | [204c69ab](https://github.com/status-im/nimbus-eth1/compare/831663a2...204c69ab) | 8h17m33s | 8h10m3s | -7m30s, -1.51% |
| 2026-02-16 17:34:13 | [956949dd](https://github.com/status-im/nimbus-eth1/commit/956949dd) | [7347f0e1](https://github.com/status-im/nimbus-eth1/compare/956949dd...7347f0e1) | 8h11m35s | 8h20m3s | 8m28s, 1.72% |
| 2026-02-16 00:43:06 | [d02b0c62](https://github.com/status-im/nimbus-eth1/commit/d02b0c62) | [6d832880](https://github.com/status-im/nimbus-eth1/compare/d02b0c62...6d832880) | 8h17m53s | 8h12m44s | -5m9s, -1.04% |
| 2026-02-14 14:29:33 | [aa6b6cb0](https://github.com/status-im/nimbus-eth1/commit/aa6b6cb0) | [c9fed3ba](https://github.com/status-im/nimbus-eth1/compare/aa6b6cb0...c9fed3ba) | 8h16m55s | 8h21m55s | 4m59s, 1.01% |
| 2026-02-11 09:32:01 | [6bc56df6](https://github.com/status-im/nimbus-eth1/commit/6bc56df6) | [49ddb40a](https://github.com/status-im/nimbus-eth1/compare/6bc56df6...49ddb40a) | 8h17m5s | 8h23m2s | 5m57s, 1.20% |
| 2026-02-10 07:54:49 | [5b27469e](https://github.com/status-im/nimbus-eth1/commit/5b27469e) | [8949cee8](https://github.com/status-im/nimbus-eth1/compare/5b27469e...8949cee8) | 8h6m38s | 8h19m22s | 12m44s, 2.62% |
| 2026-02-09 15:11:51 | [8a4d9ee1](https://github.com/status-im/nimbus-eth1/commit/8a4d9ee1) | [8fbb7957](https://github.com/status-im/nimbus-eth1/compare/8a4d9ee1...8fbb7957) | 7h57m19s | 8h9m32s | 12m13s, 2.56% |
| 2026-02-08 22:47:45 | [084bc452](https://github.com/status-im/nimbus-eth1/commit/084bc452) | [4eacf7d4](https://github.com/status-im/nimbus-eth1/compare/084bc452...4eacf7d4) | 8h6m3s | 8h0m17s | -5m46s, -1.19% |
| 2026-02-02 16:27:41 | [17182b40](https://github.com/status-im/nimbus-eth1/commit/17182b40) | [4c3cfc95](https://github.com/status-im/nimbus-eth1/compare/17182b40...4c3cfc95) | 7h56m40s | 8h7m1s | 10m20s, 2.17% |
| 2026-02-02 00:06:21 | [150ffaa1](https://github.com/status-im/nimbus-eth1/commit/150ffaa1) | [67d61541](https://github.com/status-im/nimbus-eth1/compare/150ffaa1...67d61541) | 8h8m13s | 7h57m23s | -10m50s, -2.22% |
| 2026-01-31 06:28:50 | [1bf5ca30](https://github.com/status-im/nimbus-eth1/commit/1bf5ca30) | [84408c93](https://github.com/status-im/nimbus-eth1/compare/1bf5ca30...84408c93) | 8h10m59s | 8h5m14s | -5m45s, -1.17% |
| 2026-01-29 12:22:35 | [2e07bc5a](https://github.com/status-im/nimbus-eth1/commit/2e07bc5a) | [b16ccf1d](https://github.com/status-im/nimbus-eth1/compare/2e07bc5a...b16ccf1d) | 8h7m17s | 8h14m6s | 6m49s, 1.40% |
| 2026-01-29 04:01:50 | [3306b9c4](https://github.com/status-im/nimbus-eth1/commit/3306b9c4) | [2e07bc5a](https://github.com/status-im/nimbus-eth1/compare/3306b9c4...2e07bc5a) | 8h12m50s | 8h7m17s | -5m33s, -1.13% |
| 2026-01-26 17:05:05 | [66e9119c](https://github.com/status-im/nimbus-eth1/commit/66e9119c) | [15ff468a](https://github.com/status-im/nimbus-eth1/compare/66e9119c...15ff468a) | 7h58m52s | 8h11m33s | 12m40s, 2.65% |
| 2026-01-26 08:52:39 | [929d5ba1](https://github.com/status-im/nimbus-eth1/commit/929d5ba1) | [66e9119c](https://github.com/status-im/nimbus-eth1/compare/929d5ba1...66e9119c) | 8h6m26s | 7h58m52s | -7m33s, -1.55% |
| 2026-01-26 00:31:52 | [774ad731](https://github.com/status-im/nimbus-eth1/commit/774ad731) | [929d5ba1](https://github.com/status-im/nimbus-eth1/compare/774ad731...929d5ba1) | 8h12m4s | 8h6m26s | -5m38s, -1.15% |
| 2026-01-24 23:14:14 | [a0d9a845](https://github.com/status-im/nimbus-eth1/commit/a0d9a845) | [7b0d6985](https://github.com/status-im/nimbus-eth1/compare/a0d9a845...7b0d6985) | 8h19m10s | 8h10m38s | -8m32s, -1.71% |
| 2026-01-24 14:41:30 | [ced94513](https://github.com/status-im/nimbus-eth1/commit/ced94513) | [a0d9a845](https://github.com/status-im/nimbus-eth1/compare/ced94513...a0d9a845) | 8h12m42s | 8h19m10s | 6m28s, 1.31% |
| 2026-01-19 13:55:09 | [876bf9a7](https://github.com/status-im/nimbus-eth1/commit/876bf9a7) | [8f311969](https://github.com/status-im/nimbus-eth1/compare/876bf9a7...8f311969) | 8h3m8s | 8h8m49s | 5m41s, 1.18% |
| 2026-01-14 08:01:25 | [07ecec12](https://github.com/status-im/nimbus-eth1/commit/07ecec12) | [6ea7ae8a](https://github.com/status-im/nimbus-eth1/compare/07ecec12...6ea7ae8a) | 8h13m8s | 8h7m42s | -5m25s, -1.10% |
| 2026-01-12 14:03:51 | [6135980d](https://github.com/status-im/nimbus-eth1/commit/6135980d) | [e2cbfe86](https://github.com/status-im/nimbus-eth1/compare/6135980d...e2cbfe86) | 7h59m55s | 8h10m22s | 10m26s, 2.18% |
| 2026-01-11 21:33:00 | [352a8cc9](https://github.com/status-im/nimbus-eth1/commit/352a8cc9) | [786aacba](https://github.com/status-im/nimbus-eth1/compare/352a8cc9...786aacba) | 8h10m25s | 8h4m34s | -5m51s, -1.19% |
| 2026-01-11 04:42:17 | [91afc053](https://github.com/status-im/nimbus-eth1/commit/91afc053) | [7d5b622b](https://github.com/status-im/nimbus-eth1/compare/91afc053...7d5b622b) | 8h7m55s | 8h13m9s | 5m14s, 1.07% |
| 2026-01-06 15:34:42 | [d779031a](https://github.com/status-im/nimbus-eth1/commit/d779031a) | [5503a3cc](https://github.com/status-im/nimbus-eth1/compare/d779031a...5503a3cc) | 8h17m48s | 8h10m21s | -7m26s, -1.50% |
| 2026-01-06 07:03:31 | [c030b05d](https://github.com/status-im/nimbus-eth1/commit/c030b05d) | [d779031a](https://github.com/status-im/nimbus-eth1/compare/c030b05d...d779031a) | 8h10m57s | 8h17m48s | 6m50s, 1.39% |
| 2026-01-05 14:13:53 | [f3253f49](https://github.com/status-im/nimbus-eth1/commit/f3253f49) | [406115ac](https://github.com/status-im/nimbus-eth1/compare/f3253f49...406115ac) | 8h1m16s | 8h13m10s | 11m54s, 2.47% |
| 2026-01-04 21:39:51 | [109e4a63](https://github.com/status-im/nimbus-eth1/commit/109e4a63) | [1d945822](https://github.com/status-im/nimbus-eth1/compare/109e4a63...1d945822) | 8h13m40s | 8h5m56s | -7m44s, -1.57% |
| 2026-01-03 20:18:17 | [fe3abfe4](https://github.com/status-im/nimbus-eth1/commit/fe3abfe4) | [fe162f00](https://github.com/status-im/nimbus-eth1/compare/fe3abfe4...fe162f00) | 8h6m44s | 8h13m8s | 6m24s, 1.31% |
| 2025-12-12 02:42:40 | [ee411adc](https://github.com/status-im/nimbus-eth1/commit/ee411adc) | [e12873ce](https://github.com/status-im/nimbus-eth1/compare/ee411adc...e12873ce) | 98h30m28s | 97h13m44s | -1h16m44s, -1.30% |
| 2025-12-03 22:07:55 | [cbc93369](https://github.com/status-im/nimbus-eth1/commit/cbc93369) | [670e6893](https://github.com/status-im/nimbus-eth1/compare/cbc93369...670e6893) | 96h3m33s | 97h43m58s | 1h40m25s, 1.74% |
| 2025-11-29 21:54:13 | [670e6893](https://github.com/status-im/nimbus-eth1/commit/670e6893) | [230e18fc](https://github.com/status-im/nimbus-eth1/compare/670e6893...230e18fc) | 97h37m40s | 96h3m33s | -1h34m7s, -1.61% |
| 2025-11-25 20:06:23 | [230e18fc](https://github.com/status-im/nimbus-eth1/commit/230e18fc) | [340099c1](https://github.com/status-im/nimbus-eth1/compare/230e18fc...340099c1) | 95h56m54s | 97h37m40s | 1h40m46s, 1.75% |
| 2025-11-21 19:59:19 | [340099c1](https://github.com/status-im/nimbus-eth1/commit/340099c1) | [0a3cf9dd](https://github.com/status-im/nimbus-eth1/compare/340099c1...0a3cf9dd) | 97h19m13s | 95h56m54s | -1h22m19s, -1.41% |
| 2025-10-16 16:05:06 | [d5c4af24](https://github.com/status-im/nimbus-eth1/commit/d5c4af24) | [552755a9](https://github.com/status-im/nimbus-eth1/compare/d5c4af24...552755a9) | 8h48m35s | 8h12m14s | -36m21s, -6.88% |
| 2025-10-15 21:02:30 | [1195f9b7](https://github.com/status-im/nimbus-eth1/commit/1195f9b7) | [39d70443](https://github.com/status-im/nimbus-eth1/compare/1195f9b7...39d70443) | 96h24m35s | 98h7m1s | 1h42m26s, 1.77% |
| 2025-10-12 03:25:34 | [8ee3285d](https://github.com/status-im/nimbus-eth1/commit/8ee3285d) | [59aad34c](https://github.com/status-im/nimbus-eth1/compare/8ee3285d...59aad34c) | 8h53m22s | 8h47m57s | -5m25s, -1.02% |
| 2025-10-10 23:56:21 | [0d1ae01a](https://github.com/status-im/nimbus-eth1/commit/0d1ae01a) | [348425a5](https://github.com/status-im/nimbus-eth1/compare/0d1ae01a...348425a5) | 8h50m42s | 8h59m20s | 8m38s, 1.63% |
| 2025-10-08 17:27:31 | [80ddb54c](https://github.com/status-im/nimbus-eth1/commit/80ddb54c) | [1ec00066](https://github.com/status-im/nimbus-eth1/compare/80ddb54c...1ec00066) | 8h55m44s | 8h49m55s | -5m48s, -1.09% |
| 2025-10-03 18:21:35 | [e9646ea3](https://github.com/status-im/nimbus-eth1/commit/e9646ea3) | [d34dc1a9](https://github.com/status-im/nimbus-eth1/compare/e9646ea3...d34dc1a9) | 97h31m23s | 96h29m0s | -1h2m22s, -1.07% |
| 2025-09-28 11:52:48 | [d7c6812a](https://github.com/status-im/nimbus-eth1/commit/d7c6812a) | [b5a92553](https://github.com/status-im/nimbus-eth1/compare/d7c6812a...b5a92553) | 9h4m52s | 8h54m36s | -10m16s, -1.89% |
| 2025-09-28 02:34:34 | [b5a92553](https://github.com/status-im/nimbus-eth1/commit/b5a92553) | [8413e387](https://github.com/status-im/nimbus-eth1/compare/b5a92553...8413e387) | 8h54m56s | 9h4m52s | 9m56s, 1.86% |
| 2025-09-17 12:21:10 | [3f6b570f](https://github.com/status-im/nimbus-eth1/commit/3f6b570f) | [9ccffee3](https://github.com/status-im/nimbus-eth1/compare/3f6b570f...9ccffee3) | 96h3m49s | 97h43m17s | 1h39m28s, 1.73% |
| 2025-09-15 13:51:18 | [69cc793c](https://github.com/status-im/nimbus-eth1/commit/69cc793c) | [43762789](https://github.com/status-im/nimbus-eth1/compare/69cc793c...43762789) | 8h45m32s | 8h52m48s | 7m15s, 1.38% |
| 2025-09-15 04:53:52 | [43762789](https://github.com/status-im/nimbus-eth1/commit/43762789) | [a7ac8031](https://github.com/status-im/nimbus-eth1/compare/43762789...a7ac8031) | 8h51m40s | 8h45m32s | -6m7s, -1.15% |
| 2025-09-13 12:07:46 | [9ccffee3](https://github.com/status-im/nimbus-eth1/commit/9ccffee3) | [d3f58d1e](https://github.com/status-im/nimbus-eth1/compare/9ccffee3...d3f58d1e) | 97h6m33s | 96h3m49s | -1h2m43s, -1.08% |
| 2025-09-09 10:51:39 | [d3f58d1e](https://github.com/status-im/nimbus-eth1/commit/d3f58d1e) | [8365b8a1](https://github.com/status-im/nimbus-eth1/compare/d3f58d1e...8365b8a1) | 95h54m45s | 97h6m33s | 1h11m47s, 1.25% |
| 2025-09-06 20:59:56 | [1ae79dc6](https://github.com/status-im/nimbus-eth1/commit/1ae79dc6) | [14034703](https://github.com/status-im/nimbus-eth1/compare/1ae79dc6...14034703) | 8h55m18s | 8h49m42s | -5m36s, -1.05% |
| 2025-09-05 10:47:21 | [8365b8a1](https://github.com/status-im/nimbus-eth1/commit/8365b8a1) | [85f0e552](https://github.com/status-im/nimbus-eth1/compare/8365b8a1...85f0e552) | 97h24m28s | 95h54m45s | -1h29m42s, -1.53% |
| 2025-08-13 15:57:04 | [a48162c2](https://github.com/status-im/nimbus-eth1/commit/a48162c2) | [2ea90ab0](https://github.com/status-im/nimbus-eth1/compare/a48162c2...2ea90ab0) | 9h28m53s | 8h55m48s | -33m5s, -5.82% |
| 2025-08-11 05:57:43 | [5286def0](https://github.com/status-im/nimbus-eth1/commit/5286def0) | [71959d49](https://github.com/status-im/nimbus-eth1/compare/5286def0...71959d49) | 9h17m23s | 8h51m48s | -25m34s, -4.59% |
| 2025-07-30 08:57:46 | [37891f7b](https://github.com/status-im/nimbus-eth1/commit/37891f7b) | [a30ff4a8](https://github.com/status-im/nimbus-eth1/compare/37891f7b...a30ff4a8) | 114h43m32s | 96h41m40s | -18h1m51s, -15.72% |
| 2025-07-23 00:16:18 | [deb11b56a](https://github.com/status-im/nimbus-eth1/commit/deb11b56a) | [969db723e](https://github.com/status-im/nimbus-eth1/compare/deb11b56a...969db723e) | 9h22m0s | 8h53m8s | -28m52s, -5.14% |
| 2025-07-18 11:58:41 | [2d8b7501e](https://github.com/status-im/nimbus-eth1/commit/2d8b7501e) | [5b798fe11](https://github.com/status-im/nimbus-eth1/compare/2d8b7501e...5b798fe11) | 10h24m13s | 8h55m53s | -1h28m19s, -14.15% |
| 2025-07-18 02:43:34 | [5b798fe11](https://github.com/status-im/nimbus-eth1/commit/5b798fe11) | [6ec7ab001](https://github.com/status-im/nimbus-eth1/compare/5b798fe11...6ec7ab001) | 8h56m32s | 10h24m13s | 1h27m41s, 16.34% |
| 2025-07-17 11:36:15 | [6ec7ab001](https://github.com/status-im/nimbus-eth1/commit/6ec7ab001) | [13fe6bffe](https://github.com/status-im/nimbus-eth1/compare/6ec7ab001...13fe6bffe) | 10h30m54s | 8h56m32s | -1h34m22s, -14.96% |
| 2025-07-12 13:07:17 | [a7d5ff3ea](https://github.com/status-im/nimbus-eth1/commit/a7d5ff3ea) | [60e98921b](https://github.com/status-im/nimbus-eth1/compare/a7d5ff3ea...60e98921b) | 10h40m27s | 10h30m12s | -10m14s, -1.60% |
| 2025-07-12 02:17:28 | [60e98921b](https://github.com/status-im/nimbus-eth1/commit/60e98921b) | [341384792](https://github.com/status-im/nimbus-eth1/compare/60e98921b...341384792) | 10h29m15s | 10h40m27s | 11m11s, 1.78% |
| 2025-07-11 15:17:08 | [341384792](https://github.com/status-im/nimbus-eth1/commit/341384792) | [3a009158d](https://github.com/status-im/nimbus-eth1/compare/341384792...3a009158d) | 9h7m46s | 10h29m15s | 1h21m28s, 14.87% |
| 2025-07-07 15:52:14 | [8a5825f82](https://github.com/status-im/nimbus-eth1/commit/8a5825f82) | [90892ddea](https://github.com/status-im/nimbus-eth1/compare/8a5825f82...90892ddea) | 8h57m22s | 9h3m55s | 6m32s, 1.22% |
| 2025-07-06 12:52:14 | [a30ff4a8](https://github.com/status-im/nimbus-eth1/commit/a30ff4a8) | [6ec7ab001](https://github.com/status-im/nimbus-eth1/compare/a30ff4a8...6ec7ab001) | 105h22m37s | 114h43m32s | 9h20m55s, 8.87% |
| 2025-06-16 17:40:08 | [90892ddea](https://github.com/status-im/nimbus-eth1/commit/90892ddea) | [3c572c49b](https://github.com/status-im/nimbus-eth1/compare/90892ddea...3c572c49b) | 9h8m14s | 8h57m22s | -10m52s, -1.98% |
| 2025-06-11 05:26:42 | [6ce4568e6](https://github.com/status-im/nimbus-eth1/commit/6ce4568e6) | [64d14b3c7](https://github.com/status-im/nimbus-eth1/compare/6ce4568e6...64d14b3c7) | 8h57m11s | 9h6m22s | 9m10s, 1.71% |
| 2025-06-10 20:07:28 | [64d14b3c7](https://github.com/status-im/nimbus-eth1/commit/64d14b3c7) | [0ef2e8c98](https://github.com/status-im/nimbus-eth1/compare/64d14b3c7...0ef2e8c98) | 9h7m37s | 8h57m11s | -10m25s, -1.90% |
| 2025-06-03 00:26:00 | [f5db4e4b5](https://github.com/status-im/nimbus-eth1/commit/f5db4e4b5) | [af07a5366](https://github.com/status-im/nimbus-eth1/compare/f5db4e4b5...af07a5366) | 9h18m53s | 9h7m15s | -11m38s, -2.08% |
| 2025-05-29 11:09:39 | [af07a5366](https://github.com/status-im/nimbus-eth1/commit/af07a5366) | [0c877f200](https://github.com/status-im/nimbus-eth1/compare/af07a5366...0c877f200) | 9h7m18s | 9h18m53s | 11m35s, 2.12% |
| 2025-05-27 03:12:11 | [d40f487c0](https://github.com/status-im/nimbus-eth1/commit/d40f487c0) | [aff4b93a5](https://github.com/status-im/nimbus-eth1/compare/d40f487c0...aff4b93a5) | 8h58m32s | 9h5m49s | 7m16s, 1.35% |
| 2025-05-26 17:55:15 | [aff4b93a5](https://github.com/status-im/nimbus-eth1/commit/aff4b93a5) | [20cd0c92e](https://github.com/status-im/nimbus-eth1/compare/aff4b93a5...20cd0c92e) | 9h5m56s | 8h58m32s | -7m23s, -1.36% |
| 2025-05-05 03:54:46 | [60f3d3db0](https://github.com/status-im/nimbus-eth1/commit/60f3d3db0) | [80b0fbfb6](https://github.com/status-im/nimbus-eth1/compare/60f3d3db0...80b0fbfb6) | 9h11m18s | 9h4m57s | -6m20s, -1.15% |
| 2025-04-29 07:08:56 | [91850aa8d](https://github.com/status-im/nimbus-eth1/commit/91850aa8d) | [04d44e2de](https://github.com/status-im/nimbus-eth1/compare/91850aa8d...04d44e2de) | 9h0m4s | 9h8m23s | 8m18s, 1.54% |
| 2025-04-28 21:25:53 | [04d44e2de](https://github.com/status-im/nimbus-eth1/commit/04d44e2de) | [8ba706529](https://github.com/status-im/nimbus-eth1/compare/04d44e2de...8ba706529) | 9h8m50s | 9h0m4s | -8m46s, -1.60% |
| 2025-04-24 05:43:29 | [24d1dcf46](https://github.com/status-im/nimbus-eth1/commit/24d1dcf46) | [bcff15e1c](https://github.com/status-im/nimbus-eth1/compare/24d1dcf46...bcff15e1c) | 9h13m39s | 9h5m56s | -7m42s, -1.39% |
| 2025-04-09 04:38:13 | [e19c0e79c](https://github.com/status-im/nimbus-eth1/commit/e19c0e79c) | [a1653e755](https://github.com/status-im/nimbus-eth1/compare/e19c0e79c...a1653e755) | 9h26m50s | 9h17m23s | -9m26s, -1.67% |
| 2025-04-08 09:29:07 | [408406aca](https://github.com/status-im/nimbus-eth1/commit/408406aca) | [4fee105b8](https://github.com/status-im/nimbus-eth1/compare/408406aca...4fee105b8) | 9h40m0s | 9h31m6s | -8m54s, -1.54% |
| 2025-04-05 04:47:48 | [4fee105b8](https://github.com/status-im/nimbus-eth1/commit/4fee105b8) | [9c9f9d416](https://github.com/status-im/nimbus-eth1/compare/4fee105b8...9c9f9d416) | 9h28m25s | 9h40m0s | 11m34s, 2.04% |
| 2025-03-26 15:16:31 | [9244cc9a3](https://github.com/status-im/nimbus-eth1/commit/9244cc9a3) | [8a64c5950](https://github.com/status-im/nimbus-eth1/compare/9244cc9a3...8a64c5950) | 9h22m56s | 9h33m2s | 10m6s, 1.79% |
| 2025-03-16 14:11:03 | [44db666c9](https://github.com/status-im/nimbus-eth1/commit/44db666c9) | [f7fd8c2af](https://github.com/status-im/nimbus-eth1/compare/44db666c9...f7fd8c2af) | 9h31m59s | 9h24m54s | -7m4s, -1.24% |
| 2025-03-10 13:39:39 | [b6feaf19](https://github.com/status-im/nimbus-eth1/commit/b6feaf19) | [3fda3433](https://github.com/status-im/nimbus-eth1/compare/b6feaf19...3fda3433) | 9h33m17s | 9h24m56s | -8m21s, -1.46% |
| 2025-03-04 13:13:30 | [e68a532b](https://github.com/status-im/nimbus-eth1/commit/e68a532b) | [b913e233](https://github.com/status-im/nimbus-eth1/compare/e68a532b...b913e233) | 9h20m37s | 9h28m1s | 7m24s, 1.32% |
| 2025-02-28 23:17:00 | [019b8e3a](https://github.com/status-im/nimbus-eth1/commit/019b8e3a) | [45767278](https://github.com/status-im/nimbus-eth1/compare/019b8e3a...45767278) | 9h31m0s | 9h24m56s | -6m4s, -1.06% |
| 2025-02-14 20:34:17 | [b6584153](https://github.com/status-im/nimbus-eth1/commit/b6584153) | [42bb6404](https://github.com/status-im/nimbus-eth1/compare/b6584153...42bb6404) | 9h24m46s | 9h31m28s | 6m41s, 1.19% |
| 2025-02-11 14:01:09 | [02014b38](https://github.com/status-im/nimbus-eth1/commit/02014b38) | [577e3559](https://github.com/status-im/nimbus-eth1/compare/02014b38...577e3559) | 9h10m25s | 9h27m56s | 17m31s, 3.18% |
| 2025-02-10 12:17:31 | [577e3559](https://github.com/status-im/nimbus-eth1/commit/577e3559) | [f033a404](https://github.com/status-im/nimbus-eth1/compare/577e3559...f033a404) | 9h22m40s | 9h10m25s | -12m15s, -2.18% |
| 2025-02-07 02:34:43 | [daebbfa1](https://github.com/status-im/nimbus-eth1/commit/daebbfa1) | [796c2f7c](https://github.com/status-im/nimbus-eth1/compare/daebbfa1...796c2f7c) | 9h15m34s | 9h23m40s | 8m6s, 1.46% |
| 2025-01-02 14:36:37 | [288ee280](https://github.com/status-im/nimbus-eth1/commit/288ee280) | [7c0c507f](https://github.com/status-im/nimbus-eth1/compare/288ee280...7c0c507f) | 102h33m24s | 104h20m2s | 1h46m38s, 1.73% |
| 2024-12-29 15:39:34 | [fc9077b1](https://github.com/status-im/nimbus-eth1/commit/fc9077b1) | [7c0c507f](https://github.com/status-im/nimbus-eth1/compare/fc9077b1...7c0c507f) | 9h29m48s | 9h17m26s | -12m21s, -2.17% |
| 2024-12-28 09:07:49 | [7c0c507f](https://github.com/status-im/nimbus-eth1/commit/7c0c507f) | [5182a086](https://github.com/status-im/nimbus-eth1/compare/7c0c507f...5182a086) | 9h17m19s | 9h29m48s | 12m28s, 2.24% |
| 2024-12-22 23:30:00 | [aeec74e3](https://github.com/status-im/nimbus-eth1/commit/aeec74e3) | [487743fc](https://github.com/status-im/nimbus-eth1/compare/aeec74e3...487743fc) | 9h26m32s | 9h20m22s | -6m10s, -1.09% |
| 2024-12-18 23:50:21 | [48aa410f](https://github.com/status-im/nimbus-eth1/commit/48aa410f) | [7bbb0f44](https://github.com/status-im/nimbus-eth1/compare/48aa410f...7bbb0f44) | 9h39m26s | 9h22m27s | -16m58s, -2.93% |
| 2024-12-16 02:40:07 | [0ce52342](https://github.com/status-im/nimbus-eth1/commit/0ce52342) | [650fec5a](https://github.com/status-im/nimbus-eth1/compare/0ce52342...650fec5a) | 9h14m36s | 9h34m44s | 20m8s, 3.63% |
| 2024-12-12 22:06:30 | [650fec5a](https://github.com/status-im/nimbus-eth1/commit/650fec5a) | [674e65f3](https://github.com/status-im/nimbus-eth1/compare/650fec5a...674e65f3) | 9h46m14s | 9h14m36s | -31m37s, -5.39% |
