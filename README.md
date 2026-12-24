# Filter pushdown and pruning fixes in Apache Iceberg

A list of 92 merged fixes in [apache/iceberg](https://github.com/apache/iceberg) to filter pushdown and statistics-based pruning, from 2018 to December 21, 2026. 30 of them are clear cases of queries that could return wrong results without an error.

The full list with a reason for every row is in [fixes.csv](fixes.csv). Corrections are welcome: open an issue with the PR or commit.

## Numbers

| Effect before the fix | Fixes |
|---|---:|
| Wrong results, clear | 30 |
| Wrong results, unclear | 7 |
| Crash or failed query | 48 |
| Missed pruning (extra files read) | 4 |
| Other | 3 |
| **Total** | **92** |

| Year | All fixes | Wrong results, clear |
|---|---:|---:|
| 2018 | 8 | 1 |
| 2019 | 8 | 4 |
| 2020 | 11 | 5 |
| 2021 | 10 | 1 |
| 2022 | 8 | 1 |
| 2023 | 8 | 4 |
| 2024 | 4 | 0 |
| 2025 | 6 | 2 |
| 2026 | 29 | 12 |

## What counts

Included: merged changes on `main` that correct how filters are translated, bound, or evaluated, or how the file, manifest, row group, and stripe statistics used for pruning are written and read.

Not included: aggregate pushdown, new features, refactoring, error message changes, and backports to older engine versions.

## How the list was made

1. A keyword and path search over the full git history found 104 candidates.
2. Each candidate was checked against its pull request, linked issue, or diff. Twelve were removed.
3. Each remaining fix was labelled by what the code did before it. `unclear` means the pull request does not describe an affected query.

Limits: the search can miss fixes, so the total is a lower bound. Some labels are a reading of the change, not a statement by its author. The list covers the Java repository only, not iceberg-python, iceberg-rust, iceberg-go, or iceberg-cpp.

The count says little about quality on its own. More fixes in a year can also mean more people looking.

AI tools helped with the search, the checks, and the wording. Every row links to its commit or pull request, so each label can be checked against the source.

## Clear wrong-results fixes

| Date | Fix | What went wrong |
|---|---|---|
| 2018-06-30 | [`ce2058a158`](https://github.com/apache/iceberg/commit/ce2058a158) | Metrics evaluators negated the result of an inclusive check for NOT, so files with matching rows could be skipped. |
| 2019-02-24 | [#110](https://github.com/apache/iceberg/pull/110) | Filters on nested types skipped row groups; the PR shows the query returning its row after the fix. |
| 2019-03-18 | [#131](https://github.com/apache/iceberg/pull/131) | Decimals stored as int32 or int64 were read as binary, giving wrong bounds that could skip files (issue #125). |
| 2019-03-24 | [#86](https://github.com/apache/iceberg/pull/86) | The dictionary filter ignored nulls, so a row group whose only dictionary value was excluded could be skipped although it held nulls. Port of PARQUET-1510. |
| 2019-06-27 | [#238](https://github.com/apache/iceberg/pull/238) | The reader did not advance the row group index after a read, so it read skipped groups and stopped before later matching ones. |
| 2020-02-18 | [#810](https://github.com/apache/iceberg/pull/810) | Files imported with a row count of -1 were treated as empty and skipped (issue #809). |
| 2020-05-26 | [#1069](https://github.com/apache/iceberg/pull/1069) | ORC timestamp filters mishandled values before 1970 and below a millisecond; pushdown was turned off. |
| 2020-06-27 | [#1127](https://github.com/apache/iceberg/pull/1127) | ORC date bounds shifted with the time zone; collecting them was turned off. |
| 2020-09-30 | [#1536](https://github.com/apache/iceberg/pull/1536) | ORC drops nulls for not-equal and not-in, while Iceberg keeps them, so fewer rows came back. |
| 2020-10-21 | [#1638](https://github.com/apache/iceberg/pull/1638) | Statistics from old CDH Parquet writers reported no non-null values, so row groups with data were skipped. |
| 2021-01-20 | [#2069](https://github.com/apache/iceberg/pull/2069) | NaN as a lower or upper bound made evaluators skip ORC files with matching rows (issue #1761). |
| 2022-04-13 | [#4520](https://github.com/apache/iceberg/pull/4520) | Files metadata table filters used the current partition spec for manifests written with older specs. |
| 2023-01-03 | [#6431](https://github.com/apache/iceberg/pull/6431) | The dictionary filter for notNaN ignored nulls, which match notNaN in Iceberg. |
| 2023-01-13 | [#6517](https://github.com/apache/iceberg/pull/6517) | Undefined min and max caused by NaN were read as "no values", so row groups were skipped (issue #6516). |
| 2023-01-23 | [#6633](https://github.com/apache/iceberg/pull/6633) | Copy-on-write MERGE pushed down the wrong predicate; the added test shows the data correctness problem. |
| 2023-09-19 | [#8559](https://github.com/apache/iceberg/pull/8559) | Undefined Parquet bounds were stored as real bounds, a silent correctness problem seen from Trino. |
| 2025-09-19 | [#13804](https://github.com/apache/iceberg/pull/13804) | IS NULL on a required field inside an optional struct was simplified to false, so rows were lost. |
| 2025-09-20 | [#14081](https://github.com/apache/iceberg/pull/14081) | Row group filtering for NOT NULL ignored variant columns and skipped groups with data (issue #14071). |
| 2026-01-28 | [#15127](https://github.com/apache/iceberg/pull/15127) | Manifest partition bounds pointed at a reused byte array, so binary partition bounds were wrong after a delete (issue #15128). |
| 2026-06-02 | [#16619](https://github.com/apache/iceberg/pull/16619) | Nanosecond timestamp predicates were read as microseconds on one Parquet path and matched every row. |
| 2026-06-23 | [#16922](https://github.com/apache/iceberg/pull/16922) | ORC bounds for nanosecond timestamps were stored about 1000 times too small, so files could be skipped. |
| 2026-07-20 | [#16692](https://github.com/apache/iceberg/pull/16692) | A column added with an initial default counted as all null in older files, so the default rows were dropped. |
| 2026-07-22 | [#16880](https://github.com/apache/iceberg/pull/16880) | Truncated upper bounds for variant binary values were rounded down, below real values. |
| 2026-07-31 | [#17346](https://github.com/apache/iceberg/pull/17346) | Negated filters on the all_manifests table returned no rows (issue #17345). |
| 2026-07-31 | [#17440](https://github.com/apache/iceberg/pull/17440) | Negated content filters on the entries metadata tables pruned delete manifests that matched (issue #17439). |
| 2026-08-10 | [#17397](https://github.com/apache/iceberg/pull/17397) | Variant string bounds were merged in Java string order instead of UTF-8 order, so files could be skipped. |
| 2026-08-17 | [#17656](https://github.com/apache/iceberg/pull/17656) | notStartsWith skipped row groups that also held nulls, which match in Iceberg (issue #17655). |
| 2026-09-21 | [#18069](https://github.com/apache/iceberg/pull/18069) | IS NULL on a nested field pruned row groups in which the whole struct was null. |
| 2026-10-07 | [#18005](https://github.com/apache/iceberg/pull/18005) | Concurrent runtime filtering on a shared scan could read all files and duplicate rows. |
| 2026-10-29 | [#18478](https://github.com/apache/iceberg/pull/18478) | IN and NOT IN on nanosecond timestamp partitions failed, or skipped matching files near 1970 (issue #18479). |

---

Maintained by [Yusuf Yildiz](https://github.com/yusufyildiz34), an independent contributor. This is not an Apache Software Foundation project. Apache Iceberg is a trademark of the Apache Software Foundation.
