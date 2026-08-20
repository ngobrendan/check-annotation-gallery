# Check annotation gallery

Tiny repo whose only job is a PR with every GitHub check-run annotation variant GitHub actually supports.

GitHub requires `path`, `start_line`, `end_line`, `annotation_level`, and `message`. There is no pathless / details-only annotation. Columns are only legal when `start_line == end_line`.

Open the PR's **Files changed** tab and the **annotation-gallery** check.
