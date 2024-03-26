### Where is metrics database located on the offspot?

If your offspot was builded with `offspot/image-creator`, metrics SQLite database is stored at `/data/contents/metrics/database.db`

### Where are the reverse proxy logs consumed by metrics?

On an offspot was builded with `offspot/image-creator`, reverse proxy logs are stored at `/var/log/metrics*.json` (but very limited volume is kept, only 2 files, 1MB each at most)