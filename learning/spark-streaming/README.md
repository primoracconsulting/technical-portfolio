# Modern Spark Streaming with Scala — Foundations

[Technical Portfolio](../../README.md) · Learning & practical engineering · December 2026

## Objective and scope

Revisit an earlier Spark Streaming course and its technical concepts using a modern, independently developed Scala laboratory and a private modernized working edition of the learning material. The purpose is to reinforce practical Structured Streaming knowledge, not claim authorship of the original course.

The work separates the preserved historical Spark 3 reference archive, new executable implementations, and the private modernized manuscript/reader and audio course.

## Modern implementation

| Component | Pinned local baseline |
| --- | --- |
| Apache Spark | 4.2.0 |
| Scala | 2.13.18 |
| Java / sbt | Java 17 / sbt 1.12.15 |
| Kafka broker | 4.3.1 (KRaft) |
| Spark Kafka client dependency | 3.9.2 |

These are the laboratory's recorded pins, not a claim that each component is the latest available release or that every combination is production-qualified.

| Examples | Learning objectives |
| --- | --- |
| 00–02 | Spark SQL, file-based word count, nested JSON |
| 03–05 | Kafka JSON source, notification sink, concurrent queries |
| 06–07 | Explicit-schema Avro Kafka source/sink, running aggregates |
| 08–10 | Tumbling/sliding windows, event time and watermarks |
| 11–14 | Stream/static enrichment, stream/stream joins and outer-result timing |

The laboratory includes shared Scala modules, reproducible synthetic inputs, individual lesson and testing guides, and a persistent Kafka course environment distinct from isolated regression fixtures.

## Documented technical verification

| Evidence | Recorded result |
| --- | ---: |
| Modern application exercises | 15/15 with bounded application evidence |
| Distinct regression tests (CCR-3G) | 183 (152 local + 31 Kafka) |
| Compiled projects | 25 |
| Manuscript static traceability | 30 lessons; 204 source/resource records; 82 fenced blocks (59 exact, 23 human-review-only) |

The final regression was reviewed in CCR-3H; formal owner sign-off of that recommendation was pending in the repository. Later live educational workflows for Kafka examples 03–14 have separate recorded acceptance; test totals overlap and must not be added together. The book traceability check is static, not a fresh application or Kafka run.

Limitations: some examples are intentionally modern educational alternatives. Historical Avro interoperability and Cassandra parity are not qualified; checkpoint/replay behavior does not imply universal exactly-once or bounded state. Outer-join finalization depends on watermark/event-time progress.

## Private educational deliverables

- **Foundations:** six chapters and 30 modernized lessons, with original instructional illustrations and a standalone offline HTML reader (search, navigation and technical index).
- **Audio course:** 30 lessons, total **6 h 59 min 27 s**, with 30/30 automated generation checks passing. Narration explains code and technical concepts rather than simply reading punctuation; selected audio was listened to by the owner. Complete editorial, pronunciation and teaching-quality review is not inferred from automation.
- Reusable audio-generation workflow: scripted narration preparation, read-along alignment, synthesis, playlist and validation, with generated audio kept separate from versioned tools/configuration.

## Attribution and availability

The historical reference code is from Prashant Kumar Pandey's *Spark Streaming in Scala* examples, distributed by PacktPublishing under the applicable MIT notice (2020). New laboratory implementations are separately authored with AI assistance; historical references and third-party rights are preserved. No original course media, manuscript text, example source files, private book, audio or private repository is redistributed here.

Modernization coverage has been completed for the selected Foundations lessons. Final editorial approval and publication rights remain unresolved. A separate Advanced book is future work. Public technical demonstrations may be prepared independently from reviewed, self-contained original examples.

[Return to Technical Portfolio](../../README.md)
