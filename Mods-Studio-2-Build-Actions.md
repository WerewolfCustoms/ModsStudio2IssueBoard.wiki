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
  },
},
```
### Example explanation
These examples are taken from our `AiTrafficSkin` template. This is a template that comes as default with Mods Studio 2. You can find it if you open your Mods Studio 2 installation directory, and navigate to `Data\ModProjects\ETS2\Templates\AiTrafficSkin`. This is the contents of the template folder:

![2022-02-24 19_56_57-AiTrafficSkin](https://user-images.githubusercontent.com/8348467/155589753-9af09264-f4a6-4478-b6e1-8f593a0d9c3b.png)

The above example contains only one copy pair that specifies to copy all files from the "From" folder to the "To" folder.
Both From and To paths contain variables - `{{VehicleModel}}` and `{{InternalName}}`. All MS2 build actions resolve all variables prior to execution.
So, after resolving the {{VehicleModel}}