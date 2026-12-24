# Index notes

- Composite indexes follow leftmost prefix rule.
- Run `EXPLAIN (ANALYZE, BUFFERS)` before adding covering columns.
- Partial indexes cut write overhead on sparse status columns.
