# OCamlFormat roadmap

## Ease adoption

### Make documentation more beginner friendly

- [x] (doc1) Shorten the README, aim it towards beginners, do not speak about configuration much, put the extended doc in a new file README_for_experts (for power users). Do not encourage the use of customized configuration for beginners and new users.
- [ ] (doc2) Write the specification of the expected style of formatted code, for each construct, but only for the default profile.
- [x] (doc3) Write an odoc documentation for ocamlformat-rpc-lib and make the html files available.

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

- [ ] `align-cases` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `align-constructors-decl` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `align-variants-decl` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `assignment-operator` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `break-before-in` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `break-cases` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `fit` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `nested` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `toplevel` (:warning: in 0.20.0) (:x: in 0.21.0)
  + [ ] `fit-or-vertical` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `all` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `break-collection-expressions` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `break-fun-decl` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `wrap` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `fit-or-vertical` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `smart` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `break-fun-sig` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `wrap` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `fit-or-vertical` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `smart` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `break-infix` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `break-infix-before-func` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `break-separators` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `break-sequences` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `break-string-literals` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `break-struct` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `cases-exp-indent` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `cases-matching-exp-indent` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `doc-comments` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `doc-comments-padding` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `doc-comments-tag-only` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `dock-collection-brackets` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `extension-indent` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `field-space` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `function-indent` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `function-indent-nested` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `if-then-else` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `compact` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `fit-or-vertical` (:warning: in 0.20.0) (:x: in 0.21.0)
  + [ ] `keyword-first` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `k-r` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `indent-after-in` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `indicate-multiline-delimiters` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `no` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `space` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `closing-on-separate-line` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `indicate-nested-or-patterns` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `infix-precedence` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `leading-nested-match-parens` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `let-and` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `let-binding-indent` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `let-binding-spacing` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `compact` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `sparse` (:warning: in 0.20.0) (:x: in 0.21.0)
  + [ ] `double-semicolon` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `let-module` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `match-indent` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `match-indent-nested` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `module-item-spacing` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `sparse` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `preserve` (:warning: in 0.20.0) (:x: in 0.21.0)
  + [ ] `compact` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `nested-match` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `parens-ite` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `parens-tuple` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `parens-tuple-patterns` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `sequence-blank-line` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `sequence-style` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `terminator` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `separator` (:warning: in 0.21.0) (:x: in 0.22.0)
  + [ ] `before` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `single-case` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `space-around-arrays` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `space-around-lists` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `space-around-records` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `space-around-variants` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `stritem-extension-indent` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `type-decl` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `type-decl-indent` (:warning: in 0.20.0) (:x: in 0.21.0)
- [ ] `wrap-comments` (:warning: in 0.21.0) (:x: in 0.22.0)
- [ ] `wrap-fun-args` (:warning: in 0.21.0) (:x: in 0.22.0)