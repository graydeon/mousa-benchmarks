# Final recall comparison: ripgrep, Mousa query, and one-shot retrieval

2026-12-03

| Method | Opus 5.5 | Haiku 5.5 |
| --- | ---: | ---: |
| Search scrubbed session files with ripgrep, then read and search again as needed | 33/38 | 31/38 |
| Search the same archive through Mousa query, repeating as needed | 30/38 | 24/38 |

The best one-shot result was **10/38**: full-text retrieval returned the
verbatim reference passage within a 16 KiB limit. No model read or answered
from those results.

The 38 recall needs came from real agent work on one setup and were checked
by hand. Each search used archive material available at the time of the
need, excluding the session that asked it. In the two search loops, agents
could run up to 20 shell commands. One grader checked whether each answer
recovered the reference fact. One-shot retrieval was scored by whether the
reference text appeared in the returned bytes, so the two scores measure
different things.

This is a small comparison on one person's archive. The needs and sessions
are private and not published, so it cannot be rerun from this repository.
Opus's three-answer difference does not establish that either search loop
is better in general.

Earlier results here measured embeddings, hybrid search, reranking,
supersession, and packing. This final comparison was not an ablation of
those features. For searching session history on this setup, plain files
and ripgrep did as well as or better than the indexed approach, so Mousa
kept session history in files and dropped the more elaborate retrieval
pipeline. Mousa continues to provide simple lexical search for notes and
documents, including note supersession.
