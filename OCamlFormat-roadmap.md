# OCamlFormat roadmap

## Ease adoption

### Make documentation more beginner friendly

- [ ] (doc1) Shorten the README, aim it towards beginners, do not speak about configuration much, put the extended doc in a new file README_for_experts (for power users). Do not encourage the use of customized configuration for beginners and new users.
- [ ] (doc2) Write the specification of the expected style of formatted code, for each construct, but only for the default profile.
- [ ] (doc3) Write an odoc documentation for ocamlformat-rpc-lib and make the html files available.

### Towards a single configuration

- [ ] (conf1) Gather the opinion of the community, power users, maintainers of big projects using ocamlformat, about which options, which aspect of their configuration can be modified without having a negative impact on their projects.
- [ ] (conf2) Decide for each styling option, whether it should be left untouched, be deprecated before being removed, having a behavior change of their default value. Use the specification written in (doc2) to come up with appropriate default values.

### Integration in editors

- [ ] (ide1) Improve experience with emacs (vscode is the new promoted editor but it seems the community still widely uses emacs).
  + [ ] (ide1.1) Make a survey on the ocaml forum to find out what is the feedback of the community, and privately ask the same to power users.
    * [ ] (ide1.1.1) Are they still using emacs or did they migrate to vscode?
    * [ ] (ide1.1.2) Are they satisfied with the performance?
  + [ ] (ide1.2) Lessen the development burden: factorize the development of the emacs plugin by using some library or delegate its maintenance to the emacs/melpa community, this is mainly maintenance).
  + [ ] (ide1.3) Document the exposed ocamlformat API to use by the emacs integration.
- [ ] (ide2) Improve experience with vscode (this is the primary focus).
  + [ ] (ide2.1) Add the same emacs features: format invalid files, re-indent when pressing `<tab>`, indent the new line when pressing `<enter>`.
  + [ ] (ide2.2) Document the exposed ocamlformat API to use by the vscode integration.

### Integration with dune

TODO

### Benchmark

- [ ] (bench1) Use ocaml-benchmark to benchmark the ‘format’ and ‘indent’ features.
  + [ ] (bench1.1) Pinpoint the bottlenecks, list the functions to optimize/avoid using.
  + [ ] (bench1.2) Compare the results with similar tools, ocp-indent, refmt, etc. to define what is acceptable.

## Technical improvements

### Formatting of comments

### Placement of comments

### Reduce the number of possible configurations

- [ ] `assignment-operator`
  + [ ] `end-line`
  + [ ] `begin-line`
- [ ] `break-before-in`
  + [ ] `fit-or-vertical`
  + [ ] `auto`
- [ ] `break-cases`
  + [ ] `fit`
  + [ ] `nested`
  + [ ] `toplevel`
  + [ ] `fit-or-vertical`
  + [ ] `all`
- [ ] `break-collection-expressions`
  + [ ] `fit-or-vertical`
  + [ ] `wrap`
- [ ] `break-fun-decl`
  + [ ] `wrap`
  + [ ] `fit-or-vertical`
  + [ ] `smart`
- [ ] `break-fun-sig`
  + [ ] `wrap`
  + [ ] `fit-or-vertical`
  + [ ] `smart`
- [ ] `break-infix`
  + [ ] `wrap`
  + [ ] `fit-or-vertical`
- [ ] `break-infix-before-func`
- [ ] `break-separators`
  + [ ] `after`
  + [ ] `before`
- [ ] `break-sequences`
- [ ] `break-string-literals`
  + [ ] `auto`
  + [ ] `never`
- [ ] `break-struct`
  + [ ] `force`
  + [ ] `naturals`
- [ ] `cases-exp-indent`
- [ ] `cases-matching-exp-indent`
  + [ ] `normal`
  + [ ] `compact`
- [ ] `doc-comments`
  + [ ] `after-when-possible`
  + [ ] `before-except-val`
  + [ ] `before`
- [ ] `doc-comments-padding`
- [ ] `doc-comments-tag-only`
  + [ ] `default`
  + [ ] `fit`
- [ ] `dock-collection-brackets`
- [ ] `exp-grouping`
  + [ ] `parens`
  + [ ] `preserve`
- [ ] `extension-indent`
- [ ] `field-space`
  + [ ] `loose`
  + [ ] `tight`
  + [ ] `tight-decl`
- [ ] `function-indent`
- [ ] `function-indent-nested`
  + [ ] `never`
  + [ ] `always`
  + [ ] `auto`
- [ ] `if-then-else`
  + [ ] `compact`
  + [ ] `fit-or-vertical`
  + [ ] `keyword-first`
  + [ ] `k-r`
- [ ] `indent-after-in`
- [ ] `indicate-multiline-delimiters`
  + [ ] `no`
  + [ ] `space`
  + [ ] `closing-on-separate-line`
- [ ] `indicate-nested-or-patterns`
  + [ ] `unsafe-no`
  + [ ] `space`
- [ ] `infix-precedence`
  + [ ] `indent`
  + [ ] `parens`
- [ ] `leading-nested-match-parens`
- [ ] `let-and`
  + [ ] `compact`
  + [ ] `sparse`
- [ ] `let-binding-indent`
- [ ] `let-binding-spacing`
  + [ ] `compact`
  + [ ] `sparse`
  + [ ] `double-semicolon`
- [ ] `let-module`
  + [ ] `compact`
  + [ ] `sparse`
- [ ] `match-indent`
- [ ] `match-indent-nested`
  + [ ] `never`
  + [ ] `always`
  + [ ] `auto`
- [ ] `module-item-spacing`
  + [ ] `sparse`
  + [ ] `preserve`
  + [ ] `compact`: now the default for conventional profile (#1848)
- [ ] `nested-match`
  + [ ] `wrap`
  + [ ] `align`
- [ ] `parens-ite`
- [ ] `parens-tuple`
  + [ ] `always`
  + [ ] `multi-line-only`
- [ ] `parens-tuple-patterns`
  + [ ] `multi-line-only`
  + [ ] `always`
- [ ] `sequence-blank-line`
  + [ ] `preserve-one`
  + [ ] `compact`
- [ ] `sequence-style`
  + [ ] `terminator`
  + [ ] `separator`
  + [ ] `before`
- [ ] `single-case`
  + [ ] `compact`
  + [ ] `sparse`
- [ ] `space-around-arrays`
- [ ] `space-around-lists`
- [ ] `space-around-records`
- [ ] `space-around-variants`
- [ ] `stritem-extension-indent`
- [ ] `type-decl`
  + [ ] `compact`
  + [ ] `sparse`
- [ ] `type-decl-indent`
- [ ] `wrap-comments`
- [ ] `wrap-fun-args`