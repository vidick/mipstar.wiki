## Labeling
In general, it is a good idea to label sections, theorems, definitions, equations, etc. that you add, using the `\label` command. This is because the MIP* website operates on a tag-based system, and in order to properly update the table of contents and chapters, new additions should be labeled.

The following format should be followed when labeling things:
`\label{[item-type]-[name]}`
Here, `[item-type]` and `[name]` are placeholders. 
- `[item-type]` should be any of the following: `definition`, `example`, `exercise`, `lemma`, `proposition`, `remark`, `remarks`, `situation`, `theorem`, `section`, `subsection`. 
- `[name]` can be anything you want, though we have adopted a convention of separating each word in the name by a dash (-).