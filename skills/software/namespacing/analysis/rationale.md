# Rationale

Clean code (Martin, 2008) and ubiquitous language (Evans, 2003) are well-acknowledged concepts in software engineering. There are hundreds of recipes and best practices; however, a large number of codebases still suffer from poor naming and namespacing. (I won't back up this assertion here, because my goal is to improve *your* codebase.) Poor namespacing leads to design, code and data that are unstructured, semantically ambiguous, hard to understand, coupled, and hence error-prone, hard to maintain, hard to evolve, or unnecessarily overfit to specific use cases and thus missing design, reuse, and growth opportunities.

By namespacing, I mean not only C++ namespaces, but any mechanism that organises code or data in tree-like structures: dotted module paths in Python, paths in JSON, file system paths, protocol structures, URLs, etc. In other words, namespacing is simply about semantic scoping that makes sense to the users and developers of the scope. Moreover, a single scope may span multiple media, e.g. a path leading to a configuration JSON file concatenated with the path inside the file. 

Methodologies like Domain-Driven Design (Evans, 2003) focus on clear language, especially at the problem domain level. However, this domain discipline is rarely conceptualised, devised, and maintained all the way down to the bottom of the code or data. In the thick of the code, the users/subject-matter experts and the developers are often the same software engineers or teams, whose namespacing tends to follow implicit assumptions rather than explicit articulation. There are many best practices and patterns focused on specifics of good naming (e.g., Ajmani, 2015; Arnaoudova et al., 2016; Deißenböck & Pizka, 2006; Microsoft, n.d.; OpenTelemetry Authors, n.d.), but they are often fragmented in solving specific problems and rarely give a holistic - and yet decoupled - picture of how various namespaces, scopes, and domains are organised, what they express, and how they interact with each other.

To name a couple of basic problems: in day-to-day practice, namespaces become heavily contaminated by unrelated concepts. For example, as often happens in embedded C++ code (I cannot tell why), everything sits in the same scope with no namespacing at all. One more common problem is that namespaces are inconsistently formed across domains, e.g. `motor_registry::vehicles` but `traffic::control::cars`.

Another systematically overlooked deficiency is coupling introduced by composite naming like a `server_status` class rather than `server::status`. The `server` and `server_status` classes are programmatically unrelated, and `server_status` welds two concepts semantically. One may argue that many if not most of the names in the existing code, including the good ones, are composite. Schankin et al. (2018) suggest that descriptive names improve code comprehension. I agree, but such descriptiveness comes at the price of semantic coupling as well as naming duplication (as in `servers::server_error`). Instead, this descriptiveness at a glance can be happily achieved by specifying to which semantic domain the name belongs. My point is that composite names are expensive and thus need to be under suspicion, with some of them, like `work_queue` or `linear_algebra`, surviving the scrutiny. C++ STL could have had `std::unordered::map`, `std::unordered::set`, `std::pointers::shared`, etc., thus creating semantic placeholders for more related entities at tiny cost. Unit decorators like `timeout_ms` are a special case of composite names. They are harmful as they look like they guard against a human mistake, but functionally they don't - a system-wide unit convention (e.g. International System of Units) would do a much better job. Unit decorators exemplify how composite names articulate intention without buttressing it with a programmatic commitment.

The lax approach to namespacing is often justified by going fast (and breaking things): mess *looks* simpler. Indeed, mess is oddly easier to manage sometimes. Perhaps it is because doing things in an orderly way adds cognitive load that may distract from the problem at hand. (Orderly development requires specific extra skills, as well. That's why it may feel burdensome, like any new skill - which may be a poor reason not to learn it.) As a counter-argument, namespacing is actually great for relieving the cognitive load rather than adding to it: it creates partitioned semantic spaces in which one can do whatever they want, while containing their creative chaos - hence "teenager's bedroom", not "teenager's three-storey sharehouse". Also, the designer may say that they still do not know what they are designing and thus need a clean slate. But that's what namespacing allows us to narrow down and compartmentalise: to spell out what it is that we are trying to achieve.

The namespacing analysis skill helps with all of this. It harmonises the scoping of names - in code, configuration files, directory structures, messages and logs - targeting semantic contamination, inconsistency and coupling. The skill supports both bottom-up and top-down approaches, whether starting new development or analysing and tidying semantics and structure of the existing codebase or data. Its prompts help with making namespacing consistent and cohesive throughout, but they mostly do not check the design itself conceptually or functionally - the skill thus is not a design substitute, but a design companion.

# References

Ajmani, S. (2015, February 4). Package names. *The Go Blog*. https://go.dev/blog/package-names

Arnaoudova, V., Di Penta, M., & Antoniol, G. (2016). Linguistic antipatterns: What they are and how developers perceive them. *Empirical Software Engineering, 21*(1), 104–158. https://doi.org/10.1007/s10664-014-9350-8

Deißenböck, F., & Pizka, M. (2006). Concise and consistent naming. *Software Quality Journal, 14*(3), 261–282. https://doi.org/10.1007/s11219-006-9219-1

Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.

Martin, R. C. (2008). *Clean code: A handbook of agile software craftsmanship*. Prentice Hall.

Microsoft. (n.d.). Names of namespaces. In *Framework design guidelines*. Microsoft Learn. Retrieved December 18, 2026, from https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/names-of-namespaces

OpenTelemetry Authors. (n.d.). Naming. In *OpenTelemetry semantic conventions*. Retrieved December 18, 2026, from https://opentelemetry.io/docs/specs/semconv/general/naming/

Schankin, A., Berger, A., Holt, D. V., Hofmeister, J. C., Riedel, T., & Beigl, M. (2018). Descriptive compound identifier names improve source code comprehension. In *Proceedings of the 26th Conference on Program Comprehension* (pp. 31–40). Association for Computing Machinery. https://doi.org/10.1145/3196321.3196332

# Further reading

## Naming research

Hofmeister, J., Siegmund, J., & Holt, D. V. (2017). Shorter identifier names take longer to comprehend. In *2017 IEEE 24th International Conference on Software Analysis, Evolution and Reengineering (SANER)* (pp. 217–227). IEEE. https://doi.org/10.1109/SANER.2017.7884623

> Relevant to abbreviations and aliases (e.g., `wq` for `work_queue`).

Page-Jones, M. (1992). Comparing techniques by means of encapsulation and connascence. *Communications of the ACM, 35*(9), 147–151. https://doi.org/10.1145/130994.131004

> Origin of connascence. Connascence of name: components coupled by agreeing on a name. Frames names as coupling, which underlies cross-medium namespacing.

## Naming guidelines in industry

HiveMQ. (n.d.). *Unified namespace*. Retrieved December 18, 2026, from https://www.hivemq.com/solutions/technology/unified-namespace/

Manditereza, K. (2026, February 22). Designing your UNS semantic information hierarchy. *HiveMQ Blog*. https://hivemq.com/blog/designing-your-uns-semantic-information-hierarchy

> The "unified namespace" term in industrial IoT: a single ISA-95-based topic hierarchy. Related idea, different scope; reason this skill says "namespacing throughout".

Rust Clippy Developers. (n.d.). *item_name_repetitions.rs* [Source code; lints `module_name_repetitions`, `enum_variant_names`, `module_inception`]. GitHub. Retrieved December 18, 2026, from https://github.com/rust-lang/rust-clippy/blob/master/clippy_lints/src/item_name_repetitions.rs

> Mechanised semantic duplication check: `io::Error`, not `io::IoError`.

## Software design and comparable agent skills

Berg, P. R. (n.d.). *naming-refactor* [Computer software]. Skillselion. Retrieved December 18, 2026, from https://skillselion.com/skills/paulrberg/agent-skills/naming-refactor

citypaul. (n.d.). *ubiquitous-language* [Computer software]. GitHub. Retrieved December 18, 2026, from https://github.com/citypaul/.dotfiles/blob/main/claude/.claude/skills/ubiquitous-language/SKILL.md

> Glossary as naming authority; rename freely inside a bounded context, version published names (APIs, events, schemas) deliberately.

CodeAlive-AI. (n.d.-a). *Naming audit protocol* [Computer software]. GitHub. Retrieved December 18, 2026, from https://github.com/CodeAlive-AI/awesome-agent-skills/blob/main/skills/ubiquitous-language/references/naming-audit.md

CodeAlive-AI. (n.d.-b). *ubiquitous-language* [Computer software]. GitHub. Retrieved December 18, 2026, from https://github.com/CodeAlive-AI/awesome-agent-skills/blob/main/skills/ubiquitous-language/README.md

> Glossary-based; 8 checks including synonym drift, polysemy and translation chain. Overlaps consistent naming and cross-medium namespacing; vocabulary rather than structure.

s977043. (n.d.). *ubiquitous-language-naming* [Computer software]. GitHub. Retrieved December 18, 2026, from https://github.com/s977043/river-review/blob/main/skills/midstream/ubiquitous-language-naming/SKILL.md

> Part of river-review. Diff-only review with explicit false-positive guards.
