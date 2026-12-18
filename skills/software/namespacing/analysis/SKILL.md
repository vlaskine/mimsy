---
name: mimsy-software-namespacing-analysis
description: Analyses namespace structure of proposed and existing codebases and data. Use when designing or reviewing names, directory layouts, config schemas, message definitions or log paths.
argument-hint: "[dir1, dir2, ...]"
license: BSD-3-Clause
metadata:
  author: vsevolod vlaskine
  copyright: copyright (c) 2026 vsevolod vlaskine
---

# software namespacing analysis

## Procedure
1. Agree on a cohesive scope; don't analyse a whole large codebase at once; use rule arguments as hints of which scopes to analyse.
2. Inventory the names in each medium: code, directories, files, config, CLI, messages, logs.
3. Build a table of concepts × media and look for mismatches.
4. Apply the rules below.
5. Verify each finding in the source: check for aliases, generated names, external standards and length limits.
6. Ask the user what to report: a summary table or full report; let the user switch between those two at any time. If you can't ask the user, write the full report.
7. Report a summary table with four columns: item number, lexicographically sorted problematic paths, suggested refactored paths and a brief explanation; place 'how to read the table' and 'worth to know' summary paragraphs first and then the table containing a brief explanation and an example how to apply regex filters: `/filter <regex>[,<regex>]`. On `/filter` regenerate a filtered table. Let user apply suggested changes by providing multiple item numbers or item number ranges. 
8. Provide full report by priority: major (e.g. lack of namespacing), high risk (e.g. deficiencies that quickly could create a lot of coupling as the codebase or datasets grow), or low-hanging fruit (e.g. easy or localized changes like replacing a composite name with a single-word synonym). Provide priority, location, evidence, rule (both rule number and rule name/summary), impact, options, recommendation.
9. For each recommendation, let the user choose to apply for it. If the user chooses to apply, ask if backward compatibility should be preserved.
10. If user asks to apply the recommendation without preserving backward compatibility, do apply the recommendation.
11. If user asks to apply the recommendation preserving backward compatibility, assess whether this is possible. If this is not possible, report to the user before any changes. If preserving backward compatibility is possible, localize the backward compatibility-related definitions as much as possible (e.g. keep all namespace aliases in a single header); report your projected backward compatibility method to the user; if the user chooses to proceed, apply the recommendation, preserving backward compatibility. Start from a clean git tree. If there is uncommitted code, confirm with the user whether she wants to proceed. Find all references (including strings), run the tests, show the diff.
12. After showing whatever the user chose (summary or full report), take the user back to the choice: summary, report, or cancel.
13. Let the user to return to the latest summary/report menu, using `/summary` keyword.  

## Rules
1. Consider **namespacing throughout**, i.e. consider any nested delimiter-separated naming as namespacing. E.g. conceptually, in `zoology::birds::magpie().legs()[1].toes()[2]`, **zoology:birds:magpie:legs:toes** is a namespace (whether including indices or not). This is true for both code and data.
2. **Balance design considerations**: If any of the following rules of thumb are violated, highlight, offer refactoring options, recommend the option that is most appropriate in your view based on the design and use forces. However, usage and design considerations may win over perfect namespacing.  
3. Assess **lack of namespacing**: whether the code and data artefacts such as classes, methods, functions, instances, directory structure, file names, fields in configuration or data files, etc are placed in meaningful namespaces.
4. Assess **cross-medium namespacing**: that namespacing is preserved across Javascript, C++, python, source code or data directory structure, fields in JSON configuration files, URLs, etc using the same namespacing for all of them. Highlight discrepancies.
5. Assess **namespacing consistency across namespace domains**. Sometimes, consistent namespacing without duplication is not possible. For example, `control.cars.steering.ackermann`, `control.cars.steering.parallel` for generic steering classes and `cars.4wd.control.steering` for car type specifics are hard to put under a single umbrella without creating a trashbin namespace. Assess that naming of the duplicated namespacing subsequences is aligned as much as possible.
6. Flag **trashbin namespaces**, **fat namespaces**, **God namespaces**: more than an analogy to fat base classes or God base classes. The more semantically/programmatically unrelated - or unevenly related - names a namespace contains, the more God-like or trashed it becomes. For example, `car::traffic_rules` and `car::suspension` don't belong together (perhaps should be something like `traffic::rules::cars`, `components::cars::chassis::suspension`); or `trading.db.set_ip_address()` and `trading.db.calculate_liquidity()` don't blend (perhaps should be something like `trading.db.connect( connection )` and `trading.calculate_liquidity( db )`).
7. Assess **composite names**: this is one of the strongest rules. Any composite name (a name with its elements delimited by '_', '-', or ' ') is a trade-off and introduces expensive semantic coupling more often than not, i.e. `geometry::shapes` rather than `geometrical_shapes` (where `geometry` is a subject-matter domain), or `battery::status` rather than `battery_status` (where `battery` is another class). Any composite name is a very strong indication of an unnecessarily coupled design, which drastically reduces design scalability, especially if there are multiple composite names used together. Also, refactoring is often cheap and straightforward. Those are two strong forces to opt for refactoring. There need to be very strong opposing forces to keep composite names, e.g. there is no good substitute for `focal_length` as a camera lens parameter.
8. **Unit suffix** trouble - a flavour of **composite names**: unit suffixes such as `length_cm`, `voltage_v` increase code coupling and need for unit conversions (i.e. coupling code and data), thus, suggest refactoring using a blanket unit convention, e.g. International System of Units (SI)-compliant.
9. Assess that the names are used consistently throughout, i.e. `work_queue` everywhere, not a mix of `work_queue` and `wq`. If the mix is hard to avoid (e.g. `WORK_QUEUE_` is too long a prefix in C macro names), the code should have aliases like `namespace wq = work_queue`.
10. Assess that the **namespace aliasing** is localized, i.e. fix things like `using namespace std` in C++ headers.   
11. Assess **semantic duplication** in names: a strong and simple rule, e.g. suggest changing `battery::battery_status` to `battery::status`. 
12. Assess proper **partitioning of namespacing paths**; as a test, it should be possible to copy any subtree of the config or log data to another location without reordering the path. E.g. the following would need to be fixed: `logs/20260101T12345/vehicle5/sensors/...`, rather than `logs/20260101T12345/sensors/...` on the `vehicle5`, but `logs/20260101T12345/vehicle5/sensors/...` on the data server with the logs for multiple vehicles.
13. Assess that cross-medium paths match the single-medium paths as in e.g. `vehicles/vehicle5/config.json` that contains a path `sensors/camera/focal_length`, and then `connectivity.json` elsewhere that contains `vehicles/vehicle5/sensors/camera/address`.    
14. Flag when a namespace has singular specific name (unless it is a class, instance, or general term like `geometry` or `parallelization`) or a verb (unless it is a function or method), e.g. `geometry.shape` or `graphics.render`. Prefer generic names like `geometry`, plurals like `shapes`, adjectives or participles like `rendered`, or gerunds like `rendering`. This is a strong consideration that can be outweighed only by other substantial design considerations. 
15. Assess whether namespaces could be read grammatically if possible: `rendered.shapes`, however balance against domain naming: `geometry.shapes` and `graphics.rendered.shapes.cube` is likely to be better than coupling geometry and graphics in `geometry.shapes.cube.rendered`.

