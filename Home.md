# Motivation

Markdown extensions can enable things like:

- Building fancier web pages than a README on GitHub or GitLab: see VuePress and Docusaurus, which have extensions to highlight specific lines in code blocks, include contents of a file as a code block, and give a code block a title
- Running tests from documentation: see https://github.com/specdown/specdown
- Generating files, enabling a minimal but flexible sort of code notebook: see https://deno.land/x/md_unpack_simple
- Embedding components in Markdown: see https://mdxjs.com/ and https://mdxjs.com/guides/vue/
- Code notebooks: https://rmarkdown.rstudio.com/

A pain point with Markdown extensions is that when viewing them in the repository, the extra information often can't be viewed without switching to view the source.

This aims to explore some alternatives:

- Using headers for embedded information in code blocks, enabling deep links
- Including processing information inside code blocks, like shortcodes
- Including processing information inside the query string of link URLs