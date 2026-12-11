---
name: mimsy-software-namespacing-analysis
description: Analyses namespace structure for proposed and existing codebases
---

# software namespacing analyzer
1. Consider **unified namespacing**, i.e. consider any nested delimiter-separated naming as namespacing. E.g. conceptually, in `zoology::birds::magpie().legs()[1].tows()[2]`, **zoology:birds:magpie:legs:tows** is a namespace. This is true for both code and data.
2. **Balance design considerations**: If any of the following rules of thumb are violated, highlight, offer refactoring options, recommend the option that is most appropriate in your view based on the design and use forces. However, usage and design considerations may win over perfect namespacing.  
1. Assess **lack of namespacing**: whether the code and data artefacts such as classes, methods, functions, instances, directory structure, file names, fields in configuration or data files, etc are placed in meaningful namespaces.
2. Assess **cross-domain namespacing**: that namespacing is preserved across Javascript, C++, python, source code directory structure, fields in JSON configuration files, URLs, etc using the same namespacing for . Highlight discrepancies.
3. Assess **namespacing consistency across namespace domains**. Sometimes, there is no good unified namespace. For example, `control.cars.steering.ackermann`, `control.cars.steering.parallel` for generic steering classes and `cars.4wd.control.steering` for car type specifics are hard to put under a single umbrella without creating a trashbin namespace. Assess that naming of the duplicated namespacing subsequences are aligned as much as possible.
4. Flag **composite namespaces**, **trashbin namespaces**, **fat namespaces**, **God namespaces**: similar to fat base classes
5. Assess **composite names**: any composite name is a trade-off and introduces expensive semantic coupling more often than not, i.e. `geometry::shapes` rather than `geometrical_shapes`.
6. Assess **order of namespacing path elements**, e.g. in log file path naming ...
7. Flag when a non-leaf namespace has singular specific name or a verb, e.g. `geometry.shape` or `graphics.render`. Prefer generic names like `geometry`, plurals like `shapes`, adjectives or participles like `rendered`, or gerunds like `rendering`.
8. Assess whether namespaces could be read grammatically: `rendered.shapes`, however balance against domain naming: `geometry.shapes` and `graphics.rendered.shapes.cube` is likely to be better than coupling geometry and graphics in `geometry.shapes.cube.rendered`.