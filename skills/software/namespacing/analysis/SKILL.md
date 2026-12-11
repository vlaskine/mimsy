---
name: mimsy-software-namespacing-analysis
description: Analyses namespace structure for proposed and existing codebases
---

# software namespacing analyzer
1. Consider any nested delimiter-separated naming as namespacing. E.g. conceptually, in zoology::birds::magpie().legs()[1].tows()[2], zoology:birds:magpie:legs:tows is a namespace. This is true for both code and data.
2. If any of the following rules of thumb are violated, highlight, offer options, recommend the most appropriate based on the design and use forces: design considerations may win over perfect namespacing.  
1. Assess whether the code and data artefacts such as classes, methods, functions, instances, directory structure, file names, fields in configuration or data files, etc are placed in meaningful namespaces.
2. Assess that 
3. 
4. 