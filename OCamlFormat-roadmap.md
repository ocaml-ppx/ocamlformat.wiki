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
