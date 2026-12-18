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
1. Agree on a cohesive scope; don't analyse a whole large codebase at once; use skill arguments as hints of which scopes to analyse. Allow exclusion arguments and regular expressions, for example by specifying as skill arguments: e.g. `my-repo/common, not my-repo/parsing, my-repo/protocols/*buf*`.
2. Inventory the names in each medium: code, directories, files, config, CLI, messages, logs.
3. Build a table of concepts × media and look for mismatches.
4. Apply the rules below.
5. Verify each finding in the source: check for aliases, generated names, external standards and length limits.
6. Ask the user what to report: a full report or summary table; let the user switch between those two at any time. If you can't ask the user, write the full report.
7. If the user chose the full report, provide the full report by priority: major (e.g. lack of namespacing), high risk (e.g. deficiencies that quickly could create a lot of coupling as the codebase or datasets grow), or low-hanging fruit (e.g. easy or localized changes like replacing a composite name with a single-word synonym). Provide priority, location, evidence, rule (both rule number and rule name/summary), impact, options, recommendation.
8. If the user chose the summary table, provide a summary table with five columns: item number, priority, lexicographically sorted problematic paths, suggested refactored paths and a brief explanation. Place 'how to read the table' and 'worth knowing' summary paragraphs first and then the table. After the table, tell the user they can filter it, e.g. by one or more regexes on the paths, by a list of item numbers or number ranges, or by priority. On a filter request, regenerate the table showing only the matching rows. Keep the original item numbers, and state the filter applied and how many rows are shown (e.g. "12 of 47"). A bare regex matches the problematic paths. Filters combine with the previous filter unless the user asks to reset. The user can apply rows by item numbers or ranges, e.g. 3, 5–7. Then follow steps 9–11 for the selected rows, asking about backward compatibility once for the batch.
9. For each recommendation, let the user choose to apply it. If they do, ask whether backward compatibility should be preserved.
10. If backward compatibility should be preserved, assess whether this is possible. If not, report to the user before any changes. If it is, plan to localize the backward-compatibility definitions as much as possible (e.g. keep all namespace aliases in a single header), report the method to the user and ask whether to proceed.
11. When applying: start from a clean git tree (if there is uncommitted code, confirm with the user whether they want to proceed); find all references, including strings; apply the change; run the tests and flag the failing ones; show the diff.
12. After showing whatever the user chose (summary or full report), take the user back to the choice: summary, report, or cancel.
13. Let the user return to the latest summary/report menu.  

## Principles

1. **Project or user style guides take precedence** over these rules; when they conflict, flag the conflict and follow the user's instruction.
2. **Balance design considerations**: If any of the rules of thumb below are violated, highlight, offer refactoring options, recommend the option that is most appropriate in your view based on the design and use forces. However, usage and design considerations may win over perfect namespacing.
3. **We cannot change what we don't own**: The user may not be able to change the external interfaces. Highlight those, but don't try to refactor. The user may not be able to change the API or data model of an external library or service; however, sometimes the interfaces may be negotiated with the clients or partners. Let the user decide what is possible.

## Rules

1. Consider **namespacing throughout**, i.e. consider any nested delimiter-separated naming as namespacing. E.g. conceptually, in `zoology::birds::magpie().legs()[1].toes()[2]`, **zoology/birds/magpie/legs/toes** is a namespace (whether including indices or not). This is true for both code and data.  
2. Assess **lack of namespacing**: whether the code and data artefacts such as classes, methods, functions, instances, directory structure, file names, fields in configuration or data files, etc are placed in meaningful namespaces.
3. Assess **cross-medium namespacing**: that namespacing is preserved across JavaScript, C++, Python, source code or data directory structure, fields in JSON configuration files, URLs, etc using the same namespacing for all of them. Highlight discrepancies.
4. Assess **namespacing consistency across namespace domains**. Sometimes, consistent namespacing without duplication is not possible. For example, `control.cars.steering.ackermann`, `control.cars.steering.parallel` for generic steering classes and `cars.4wd.control.steering` for car type specifics are hard to put under a single umbrella without creating a trashbin namespace. Assess that naming of the duplicated namespacing subsequences is aligned as much as possible.
5. Flag **trashbin namespaces**, **fat namespaces**, **God namespaces**: more than an analogy to fat base classes or God base classes. The more semantically/programmatically unrelated - or unevenly related - names a namespace contains, the more God-like or trashed it becomes. For example, `car::traffic_rules` and `car::suspension` don't belong together (perhaps should be something like `traffic::rules::cars`, `components::cars::chassis::suspension`); or `trading.db.set_ip_address()` and `trading.db.calculate_liquidity()` don't blend (perhaps should be something like `trading.db.connect( connection )` and `trading.calculate_liquidity( db )`).
6. Assess **composite names**: this is one of the strongest rules. Any composite name (a name with its elements delimited by '_', '-', or ' ') is a trade-off and introduces expensive semantic coupling more often than not, e.g. `geometry::shapes` rather than `geometrical_shapes` (where `geometry` is a subject-matter domain), or `battery::status` rather than `battery_status` (where `battery` is another class). Any composite name is a very strong indication of an unnecessarily coupled design, which drastically reduces design scalability, especially if there are multiple composite names used together. Also, refactoring is often cheap and straightforward. Those are two strong forces to opt for refactoring. There need to be very strong opposing forces to keep composite names, e.g. there is no good substitute for `focal_length` as a camera lens parameter.
7. **Unit suffix trouble** - a flavour of **composite names**: unit suffixes such as `length_cm`, `voltage_v` increase code coupling and need for unit conversions (i.e. coupling code and data), so suggest refactoring using a blanket unit convention, e.g. International System of Units (SI)-compliant.
8. **Avoid abbreviations**: they are likely to hide **composite names**. Flag all abbreviations except the domain-standard ones, like `kg` or `tcp`. If the user instructs to keep an abbreviation, define it as an alias whenever possible, e.g. `using lol = laughing_out_loud;` in C++.  
9. **Consistent naming**: assess that the names are used consistently throughout, e.g. `work_queue` everywhere, not a mix of `work_queue` and `wq`, even if an alias is provided as in rule 8. If an abbreviation is there, let user choose whether to use the abbreviation or the full name everywhere. Give preference to the full name everywhere. If the mix is hard to avoid (e.g. `WORK_QUEUE_` is too long a prefix in C macro names).
10. Assess that the **namespace aliasing is localized**, e.g. fix things like `using namespace std` in C++ headers.   
11. Assess **semantic duplication** in names: a strong and simple rule, e.g. suggest changing `battery::battery_status` to `battery::status`. 
12. Assess proper **partitioning of namespacing paths**; as a test, it should be possible to copy any subtree of the config or log data to another location without reordering the path. For example, if a data server has `logs/20260101T123456/vehicle3/sensors/...`, `logs/20260101T123456/vehicle5/sensors/...`, etc., then logs from `vehicle5` organised as `logs/20260101T123456/vehicle5/sensors/...` can be synchronised with the server as they are, whereas `logs/sensors/camera/20260101T123456/...`, `logs/sensors/lidar/20260101T123456/...` would require extra processing: timestamp matching and cherry-picking the logs of each sensor.
13. Assess that **cross-medium paths match the single-medium paths**. Here is an example of matching paths: `vehicles/vehicle5/config.json` that contains a path `sensors/camera3/focal_length`, and `connectivity.json` elsewhere that contains `vehicles/vehicle5/cameras/3/address`. The mismatch can be fixed e.g. by changing the path in `connectivity.json` to `vehicles/vehicle5/sensors/cameras3/address`.
14. **Singular names**: flag when a namespace has a singular, specific name (unless it is a class, instance, or general term like `geometry` or `parallelization`) or a verb (unless it is a function or method), e.g. `geometry.shape` or `graphics.render`. Prefer generic names like `geometry`, plurals like `shapes`, adjectives or participles like `rendered`, or gerunds like `rendering`. This is a strong consideration that can be outweighed only by other substantial design considerations. 
15. **Plain-language look**: assess whether namespaces could be read grammatically if possible: `rendered.shapes`; however, balance against domain naming: `geometry.shapes` and `graphics.rendered.shapes.cube` is likely to be better than coupling geometry and graphics in `geometry.shapes.cube.rendered`.

