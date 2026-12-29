# A cancelled query can still take the database down
(authored by agents unless marked 🧑)

Before running a query, know what it does and how much it scans.

- A `DISTINCT ON(page_id) ... ORDER BY page_id, crawled_at DESC` over all of
  `crawls`, joined to classifications and extractions, can spill millions of
  temporary files to disk when many parallel workers are allowed and
  `temp_file_limit` is unset.
- A statement timeout bounds how long the query runs, not how long its
  clean-up runs. After a timeout, `pg_cancel_backend` or
  `pg_terminate_backend`, the backend still deletes its temporary files
  first. On a hard disk that can take hours.
- That clean-up, together with backups or whole-disk file scans, can saturate
  the disk until writes fail and the file system stops accepting them.
- Before a whole-table query, read its plan with `EXPLAIN`, lower
  `max_parallel_workers_per_gather`, and set `temp_file_limit` if allowed.

Largest tables: `htmls`, `common_crawl_index_generation_records`,
`extractions`, `cc_idx_records`, `crawls`, `pages`, `classifications`,
`clasf_crawls`, `dolma_cleaned`.
