# Mods Studio 2 Build Actions

1. [CopyFile](#copyfile)

## 1. CopyFile
Copies file(s) from one location to another

It can contains one or multiple `CopyPair` elements within the `Paths` tag.

If the "From" paths start with `\` it's assumed source is relative to the mod build folder.
Otherwise, it's assumed it's relative to the Template folder.

"From" path can also be a folder or a path that contains wildcards in the file name. 
In that case, "To" has to be a path to a folder. 
If the search pattern is empty or `*.*`, the copy operation will be recursive over all
child folders. Otherwise it's contained to top directory only.

### XML Example:
```
<Action xsi:type="CopyFile">
  <Paths>
    <CopyPair>
      <From>{{VehicleModel}}\vehicle\ai\truck\ms2\</From>
      <To>vehicle\ai\ms2\{{InternalName}}\</To>
    </CopyPair>
  </Paths>
</Action>
```
### C# Example:
```
new CopyFile()
{
    Paths = new List<CopyPair>()
    {
        new CopyPair()
        {
            From = @"{{VehicleModel}}\vehicle\ai\truck\ms2\",
            To = @"vehicle\ai\ms2\{{InternalName}}\"
        },
    }
},
```