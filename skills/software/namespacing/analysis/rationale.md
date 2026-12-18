# Rationale

Clean code (Martin, 2008) and ubiquitous language (Evans, 2003) are well-acknowledged concepts in software engineering. There are hundreds of recipes and best practices; however, the majority of codebases still suffer from poor naming and namespacing. This leads to design, code and data that are unstructured, semantically ambiguous, hard to understand, coupled, and hence error-prone, hard to maintain, hard to evolve, or unnecessarily overfit to specific use cases and thus missing design, reuse, and growth opportunities.

By namespacing, I mean not only C++ namespaces, but any mechanisms that organise code or data in tree-like structures: dotted module paths in Python, paths in JSON, file system paths, URLs, etc. In a word, namespacing is simply about semantic scoping that makes sense to the users of a scope and developers.

Methodologies like Domain-Driven Design (Evans, 2003) focus on clear language, especially at the problem domain level. However, this domain discipline is rarely conceptualised, devised, and maintained throughout, down to the bottom of the code or data, where in the thick of it, the users/subject-matter experts and the developers are often the same software engineers or teams. There are many best practices and patterns focused on specifics of good naming (e.g., Ajmani, 2015; Arnaoudova et al., 2016; Deißenböck & Pizka, 2006; Microsoft, n.d.; OpenTelemetry Authors, n.d.), but they are often relatively fragmented in solving specific problems and may not present a holistic - and yet decoupled - picture of how various namespaces, scopes, and domains are organised, what they express, and how they interact with each other.

To name a few basic problems, too often, in day-to-day practice, namespaces become heavily contaminated by unrelated concepts. For example, as often happens in embedded C++ code (I cannot tell why), everything sits in the same scope with no namespacing at all; or namespaces are inconsistently formed across domains, `motor_registry::vehicles` but `traffic::control::cars` as a basic example.

As another systematically overlooked deficiency, names get coupled by composite naming like `server_status` class rather than `server::status`, the former making the `server` and `server_status` classes programmatically unrelated and welding two concepts semantically. One may argue that many if not most of the names in the existing code, including the good ones are composite. Schankin et al. (2018) suggest that descriptive names improve code comprehension. I agree, but such descriptiveness comes at the price of semantic coupling as well as naming duplication (as in `servers::server_error`). Instead, this descriptiveness at a glance can be happily achieved by specifying to which semantic domain the name belongs. My point is that all composite names need to be under suspicion, with some of them like `work_queue` or `linear_algebra` surviving the scrutiny. C++ STL could have had `std::unordered::map`, `std::unordered::set`, `std::pointers::shared`, etc., thus creating semantic placeholders for more related entities at tiny cost. A special case of composite names is harmful unit decorators like `timeout_ms`, which look like they guard against a human mistake, but functionally they don't - a system-wide unit convention (e.g. International System of Units) would do a much better job.

This lax approach is often justified by going fast (and breaking things): indeed, mess is oddly easier to manage sometimes. Perhaps it is because doing things in an orderly way adds cognitive load that may distract from the problem at hand. (Orderly development requires specific extra skills, as well. That's why it may feel burdensome, like any new skill - which may be a poor reason not to learn it.) As a counter-argument, namespacing is actually great for relieving the cognitive load rather than adding to it: it creates partitioned semantic spaces in which one can do whatever they want, while containing their creative chaos - hence "teenager's bedroom", not "teenager's three-storey shared house". Also, the designer may say that they still do not know what they are designing and thus need a clean slate. But that's what namespacing helps to narrow down and compartmentalise: to spell out what it is that we are trying to achieve.

The namespacing analysis skill harmonises the scoping of names - in code, configuration files, directory structures, messages and logs - targeting the contamination, inconsistency and coupling described above. The skill helps with working both bottom up when starting new development and top down when analysing and tidying semantics and structure of the existing codebase or data. Its prompts help with making namespacing consistent and cohesive throughout, but they mostly do not check the design itself conceptually or functionally - the skill thus is not a design substitute, but a design companion.

# References

## Naming research

Arnaoudova, V., Di Penta, M., & Antoniol, G. (2016). Linguistic antipatterns: What they are and how developers perceive them. *Empirical Software Engineering, 21*(1), 104–158. https://doi.org/10.1007/s10664-014-9350-8

> Catalogue of 17 recurring inconsistencies between names, documentation and behaviour; related to grammatical reading of names.

Deißenböck, F., & Pizka, M. (2006). Concise and consistent naming. *Software Quality Journal, 14*(3), 261–282. https://doi.org/10.1007/s11219-006-9219-1

> Formal model of names as a bijective mapping to concepts; homonyms and synonyms as comprehension problems; compound names. Theoretical basis for consistent naming and semantic duplication. An earlier version appeared at IWPC 2005.

Hofmeister, J., Siegmund, J., & Holt, D. V. (2017). Shorter identifier names take longer to comprehend. In *2017 IEEE 24th International Conference on Software Analysis, Evolution and Reengineering (SANER)* (pp. 217–227). IEEE. https://doi.org/10.1109/SANER.2017.7884623

> Relevant to abbreviations and aliases (e.g., `wq` for `work_queue`).

Page-Jones, M. (1992). Comparing techniques by means of encapsulation and connascence. *Communications of the ACM, 35*(9), 147–151. https://doi.org/10.1145/130994.131004

> Origin of connascence. Connascence of name: components coupled by agreeing on a name. Frames names as coupling, which underlies cross-medium namespacing.

Schankin, A., Berger, A., Holt, D. V., Hofmeister, J. C., Riedel, T., & Beigl, M. (2018). Descriptive compound identifier names improve source code comprehension. In *Proceedings of the 26th Conference on Program Comprehension* (pp. 31–40). Association for Computing Machinery. https://doi.org/10.1145/3196321.3196332

> Semantic defects found about 14% faster with descriptive compound names. Counter-evidence that the composite names rule has to address.

## Naming guidelines in industry

Ajmani, S. (2015, February 4). Package names. *The Go Blog*. https://go.dev/blog/package-names

> Avoid repetition of the package name in exported names; break up `util`, `common`, `misc` packages. Supports semantic duplication and trashbin namespaces.

HiveMQ. (n.d.). *Unified namespace*. Retrieved December 18, 2026, from https://www.hivemq.com/solutions/technology/unified-namespace/

Manditereza, K. (2026, February 22). Designing your UNS semantic information hierarchy. *HiveMQ Blog*. https://hivemq.com/blog/designing-your-uns-semantic-information-hierarchy

> The "unified namespace" term in industrial IoT: a single ISA-95-based topic hierarchy. Related idea, different scope; reason this skill says "namespacing throughout".

Microsoft. (n.d.). Names of namespaces. In *Framework design guidelines*. Microsoft Learn. Retrieved December 18, 2026, from https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/names-of-namespaces

> Consider plural namespace names; organise by technology, not organisation; but do not introduce generic type names such as `Node` or `Message`. Partly supports and partly contradicts semantic duplication (`battery::status`).

OpenTelemetry Authors. (n.d.). Naming. In *OpenTelemetry semantic conventions*. Retrieved December 18, 2026, from https://opentelemetry.io/docs/specs/semconv/general/naming/

> Dot-delimited namespaces; `{object}.{property}` rather than `{object}_{property}` if the object could have other properties; snake_case only within a segment; metric namespaces not pluralised. The closest published analogue of the composite names rule, with a usable decomposition test.

Rust Clippy Developers. (n.d.). *item_name_repetitions.rs* [Source code; lints `module_name_repetitions`, `enum_variant_names`, `module_inception`]. GitHub. Retrieved December 18, 2026, from https://github.com/rust-lang/rust-clippy/blob/master/clippy_lints/src/item_name_repetitions.rs

> Mechanised semantic duplication check: `io::Error`, not `io::IoError`.

## Software design and comparable agent skills

Berg, P. R. (n.d.). *naming-refactor* [Computer software]. Skillselion. Retrieved December 18, 2026, from https://skillselion.com/skills/paulrberg/agent-skills/naming-refactor

citypaul. (n.d.). *ubiquitous-language* [Computer software]. GitHub. Retrieved December 18, 2026, from https://github.com/citypaul/.dotfiles/blob/main/claude/.claude/skills/ubiquitous-language/SKILL.md

> Glossary as naming authority; rename freely inside a bounded context, version published names (APIs, events, schemas) deliberately.

CodeAlive-AI. (n.d.-a). *Naming audit protocol* [Computer software]. GitHub. Retrieved December 18, 2026, from https://github.com/CodeAlive-AI/awesome-agent-skills/blob/main/skills/ubiquitous-language/references/naming-audit.md

CodeAlive-AI. (n.d.-b). *ubiquitous-language* [Computer software]. GitHub. Retrieved December 18, 2026, from https://github.com/CodeAlive-AI/awesome-agent-skills/blob/main/skills/ubiquitous-language/README.md

> Glossary-based; 8 checks including synonym drift, polysemy and translation chain. Overlaps consistent naming and cross-medium namespacing; vocabulary rather than structure.

Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.

> Ubiquitous language and bounded contexts.

Martin, R. C. (2008). *Clean code: A handbook of agile software craftsmanship*. Prentice Hall.

s977043. (n.d.). *ubiquitous-language-naming* [Computer software]. GitHub. Retrieved December 18, 2026, from https://github.com/s977043/river-review/blob/main/skills/midstream/ubiquitous-language-naming/SKILL.md

> Part of river-review. Diff-only review with explicit false-positive guards.

## Skill format

Agent Skills. (n.d.). *Specification*. Retrieved December 18, 2026, from https://agentskills.io/specification

Anthropic. (n.d.). *Claude Code skills*. Claude Code Docs. Retrieved December 18, 2026, from https://code.claude.com/docs/en/skills
