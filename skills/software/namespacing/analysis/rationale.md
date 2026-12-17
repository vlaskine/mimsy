# Rationale

Clean code (Martin 2008) and ubiquitous language (Evans, 2003) are well-acknowledged and well-researched concepts in software engineering. There are hundreds of recipes and best practices, however the majority of codebases still suffer from poor naming and namespacing. This leads to the design, code, and data, which are unstructured, semantically ambiguous, hard to understand, coupled, and hence error-prone, hard to maintain, hard to evolve, or unnecessarily overfit to specific use cases and thus missing design, reuse, and growth opportunities.

By namespacing, I mean not only C++ namespaces, but any mechanisms that organise code or data in tree-like structures: dotted module paths in python, paths in JSON, file system paths, URLs, etc. In a word, namespacing is simply about semantic scoping that makes sense to the users of a scope and developers.

Methodologies like Domain Driven Design (Evans, 2003) focus on clear language, especially at the problem domain level. However, this domain discipline rarely is conceptualised, devised, and maintained throughout to the bottom of the code or data, where in the thick of it, the users/subject-matter experts and the developers often are the same software engineers or teams. There are many best practices and patterns focused on specifics of good naming (refs!), but they often are relatively fragmented in solving specific problems and may not present a holistic - and yet decoupled - picture of how various namespaces, scopes, and domains are organized, what they express, and how they interact with each other.

To name a few basic problems, too often, in day-to-day practice, namespaces become heavily contaminated by unrelated concepts. For example, as it often happens in the embedded C++ code (I cannot tell why), everything sits in the same scope with no namespacing at all. Names get coupled by composite naming like `server_status` class rather than `server::status`, the former making the `server` and `server_status` classes unrelated, while `server_status` name semantically welded together. Or harmful unit decorators like `timeout_ms`, which look like they guard against a human mistake, but functionally they don't - a system-wide unit convention (e.g. ISO) would do a much better job. Namespaces are inconsistently formed across domains, `motor_registry::vehicles` but `traffic::control::cars` as a basic example.

This lax approach often gets justified by going fast (and breaking things): indeed, weirdly, sometimes mess is easier to manage. The explanation is perhaps that doing things orderly requires extra cognitive load that may distract from the problem at hand. (Orderly development requires specific extra skills, as well.) As a counter-argument, namespacing is actually great for that: it creates partitioned semantic spaces in which one can do whatever she wants - that's why "teenager's bedroom", not "teenager's three-storey household". Also, the designer may say that she still does not know what she is designing and thus needs a clean slate. But that's what namespacing helps to narrow down and compartmentalise, as well - work out what is it that we are trying to create.

The namespacing analysis skill helps with working both bottom up when starting new development and top-down when analysing and tidying semantics and structure of the existing codebase or data. The namespacing analysis prompts help with making namespacing consistent and cohesive throughout, but they mostly do not check the design itself conceptually or functionally - the skill thus is not a design substitution, but a design companion.

# References

## Naming research
- F. Deißenböck, M. Pizka. [Concise and consistent naming](https://wwwbroy.in.tum.de/publ/papers/deissenboeck_pizka_identifier_naming.pdf). Software Quality Journal 14, 2006, pp. 261–282, [doi:10.1007/s11219-006-9219-1](https://doi.org/10.1007/s11219-006-9219-1); earlier version at IWPC 2005. Formal model of names as a bijective mapping to concepts; homonyms and synonyms as comprehension problems; compound names. Theoretical basis for consistent naming and semantic duplication.
- V. Arnaoudova, M. Di Penta, G. Antoniol. [Linguistic antipatterns: what they are and how developers perceive them](https://publications.polymtl.ca/34761/). Empirical Software Engineering, 2016, [doi:10.1007/s10664-014-9350-8](https://doi.org/10.1007/s10664-014-9350-8). Catalogue of 17 recurring inconsistencies between names, documentation and behaviour; related to grammatical reading of names.
- A. Schankin et al. [Descriptive compound identifier names improve source code comprehension](https://dl.acm.org/doi/10.1145/3196321.3196332). ICPC 2018. Semantic defects found about 14% faster with descriptive compound names. Counter-evidence that the composite names rule has to address.
- J. Hofmeister, J. Siegmund, D. V. Holt. [Shorter identifier names take longer to comprehend](https://www.se.cs.uni-saarland.de/publications/docs/HoSeHo17.pdf). SANER 2017. Relevant to abbreviations and aliases (e.g. `wq` for `work_queue`).
- [Connascent software components](https://en.wikipedia.org/wiki/Connascent_software_components) (connascence, after M. Page-Jones). Connascence of name: components coupled by agreeing on a name. Frames names as coupling, which underlies cross-medium namespacing.
- [Detecting and tracking cross-language identifiers through history mining](https://tmi.pst.ifi.lmu.de/frontend/show/209.html). Identifiers shared across languages via strings; finds incomplete renames. Closest research to cross-medium namespacing.

## Naming guidelines in industry
- OpenTelemetry. [Semantic conventions: naming](https://opentelemetry.io/docs/specs/semconv/general/naming/). Dot-delimited namespaces; `{object}.{property}` rather than `{object}_{property}` if the object could have other properties; snake_case only within a segment; metric namespaces not pluralized. The closest published analogue of the composite names rule, with a usable decomposition test.
- Rust Clippy. [`module_name_repetitions`, `enum_variant_names`, `module_inception`](https://github.com/rust-lang/rust-clippy/blob/master/clippy_lints/src/item_name_repetitions.rs). Mechanised semantic duplication check: `io::Error`, not `io::IoError`.
- A. Gerrand. [Package names](https://go.dev/blog/package-names). The Go Blog, 2015. Avoid repetition of the package name in exported names; break up `util`, `common`, `misc` packages. Supports semantic duplication and trashbin namespaces.
- Microsoft. [Names of namespaces](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/names-of-namespaces). .NET Framework Design Guidelines. Consider plural namespace names; organise by technology, not organisation; but do not introduce generic type names such as `Node` or `Message`. Partly supports and partly contradicts semantic duplication (`battery::status`).
- HiveMQ. [Unified Namespace](https://www.hivemq.com/solutions/technology/unified-namespace/) and [Designing your UNS semantic information hierarchy](https://hivemq.com/blog/designing-your-uns-semantic-information-hierarchy). The "unified namespace" term in industrial IoT: a single ISA-95-based topic hierarchy. Related idea, different scope; reason this skill says "namespacing throughout".

## Software design and comparable agent skills
- E. Evans. Domain-Driven Design: Tackling Complexity in the Heart of Software. Addison-Wesley, 2003. Ubiquitous language and bounded contexts.
- CodeAlive-AI. [ubiquitous-language](https://github.com/CodeAlive-AI/awesome-agent-skills/blob/main/skills/ubiquitous-language/README.md) skill, with [naming audit protocol](https://github.com/CodeAlive-AI/awesome-agent-skills/blob/main/skills/ubiquitous-language/references/naming-audit.md). Glossary-based; 8 checks including synonym drift, polysemy and translation chain. Overlaps consistent naming and cross-medium namespacing; vocabulary rather than structure.
- citypaul. [ubiquitous-language](https://github.com/citypaul/.dotfiles/blob/main/claude/.claude/skills/ubiquitous-language/SKILL.md) skill. Glossary as naming authority; rename freely inside a bounded context, version published names (APIs, events, schemas) deliberately.
- Martin, R. C. (2008). Clean code: A handbook of agile software craftsmanship. Prentice Hall.
- s977043. [ubiquitous-language-naming](https://github.com/s977043/river-review/blob/main/skills/midstream/ubiquitous-language-naming/SKILL.md) skill (river-review). Diff-only review with explicit false-positive guards.

## Skill format
- [Agent Skills specification](https://agentskills.io/specification).
- Anthropic. [Claude Code skills](https://code.claude.com/docs/en/skills).

# todo

- all references: use the same standard
