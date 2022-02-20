# Mods Studio 2 Build Actions

1. [CopyFile](#copyfile)

## 1. CopyFile
Copies file(s) from one location to another

If the paths start with `\` it's assumed source is relative to the mod build folder.
Otherwise, it's assumed it's relative to the Template folder.

"From" path can also be a folder or a path that contains wildcards in the file name.
In that case, "To" has to be a path to a folder.

[create an anchor](#anchors-in-markdown)