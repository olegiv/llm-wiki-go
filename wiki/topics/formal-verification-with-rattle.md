# Formal verification with Rattle

## Summary

oCMS v0.38.0 uses Rattle as an independent reference for blog pagination.
Go and SQLite serve requests. An ordinary test run compares SQLite with
302 recorded results across 52 sets of eligible articles. Neither deployment
nor ordinary tests require a Rattle installation.

## Which posts belong on a page?

First apply visibility, language and publication rules. A scheduled post
is eligible at its publication time, never before. The blog reads the
count, page and Recent Posts from one SQLite snapshot. Separate Go tests
cover eligibility, the snapshot and the rendered pages.

The Rattle function takes the eligible IDs and dates. Newer dates come
first, undated articles come last and higher IDs win ties. For three posts
with the same date and IDs 9, 10 and 2, a page size of two gives 10 and 9
on the first page and 2 on the second. The proof covers the page length
and the identity of each article at its position for a fixed valid input
with distinct IDs. The comparisons give regression evidence for SQLite.
The proof covers neither SQL nor the decision to publish an article.

## How to investigate a regression

From the oCMS repository root, run the focused tests.

```bash
go test -count=1 -run '^(TestBlog|TestSidebar)' ./internal/store ./internal/handler
```

- For a wrong ID or position, check `ReadBlogPage`, `ListRecentBlogPosts`
  and `TestBlogRattleReference` in `internal/store`. The test checks sidebar
  ordering when page one covers the Recent Posts list.
- For an early publication, check `TestBlogEligibility`,
  `TestBlogPublicationAndPagination` and `TestSidebarPublication`.
- Preserve `internal/store/testdata/blog_rattle.json` while investigating.
  Generating expectations from SQL would hide the very error being tested.
  The [reference README](https://github.com/olegiv/ocms-go/blob/v0.38.0/internal/store/testdata/rattle/README.md)
  explains how to run the optional live comparison with a trusted executable
  via `OCMS_RATTLE_FEED`. Review any change to the ordering rule against the
  specification and proofs before recording new answers.

The [GitHub wiki walkthrough](https://github.com/olegiv/ocms-go/wiki/Formal-Verification-with-Rattle)
includes the example, the pilot timings and the limits of comparing native
Go with translated Rattle on the Mac.

## Sources

- [README and focused test command](../sources/readme.md)
- [Release 0.38.0](../sources/changelog.md)
- [Codex test guidance](../sources/agents.md)
- [Claude Code diagnosis and maintenance](../sources/claude.md)
- [Wiki guide](../sources/wiki-home.md) and [navigation](../sources/wiki-sidebar.md)
