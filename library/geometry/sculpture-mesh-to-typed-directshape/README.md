# ARPL-GEO-0006 rev 1: Sculpture mesh from Blender to one typed DirectShape that carries spec parameters and per-material appearance

_Generated from this pack's files by tools/build_catalogs.py. Edit manifest.json, intent.md, vNN/ or final/rule.json instead._

| | |
|---|---|
| Level | 2 |
| Work class | W1 |
| Status | candidate |
| Use when | An organic sculpted object (statue, bust, ornament, themed figure) modelled in Blender or another mesh tool must become a native Revit element; The element has to carry type data for downstream specifications: Type Mark, Description, Keynote and specified materials; A dense mesh with several materials must display each material in Shaded and Realistic views; A mesh payload is too large to embed in a code-execution call |
| Not for | Geometry that must stay editable or parametric in Revit (model it as a family instead); Joins, cuts, voids or material takeoffs with measured area and volume: mesh geometry gives none (needs closed solids); Rhino or CAD solids that can enter as closed solids or through a family (see ARPL-GEO-0005 for closed envelopes) |
| Workflows | geometry, interoperability, parameters-data, views-graphics |
| Disciplines | architecture, themed-entertainment |
| Project types | generic |
| Revit tested | 2024 |
| API | TessellatedShapeBuilder, TessellatedShapeBuilderTarget.Mesh, TessellatedShapeBuilderFallback.Salvage, TessellatedShapeBuilderResult.GetGeometricalObjects, TessellatedFace, DirectShapeType.Create, DirectShapeType.SetShape, DirectShapeLibrary.AddDefinitionType, DirectShape.CreateElementInstance, DirectShape.SetTypeId, DirectShape.SetShape, Mesh.MaterialElementId, Material.Create, AppearanceAssetElement.Duplicate, Autodesk.Revit.DB.Visual.AppearanceAssetEditScope, AssetPropertyDoubleArray4d.SetValueAsColor, ExternalDefinitionCreationOptions, SpecTypeId.Reference.Material, TypeBinding, GroupTypeId.Materials, ViewSchedule.CreateMaterialTakeoff, View3D.SetSectionBox, View3D.CropBox, Document.ExportImage, ImageExportOptions, Selection.SetElementIds |
| Failure patterns | FP05, FP06, FP31, FP66, FP83, FP84, FP85 |
| Contributors | Gottfried Schmidtke with Claude |

**Intent:** A sculpture is first modelled in Blender (from an image). It must then become a native Revit element that downstream specifications can use: one element with a type, a Type Mark, a Description and specified materials (here hair, skin, eyes), shown in its own colours in Shaded and Realistic views. The geometry itself does not need to be editable in Revit.

## Learning curve

| Version | Instruction | Result | Problem | Found by |
|---|---|---|---|---|
| v01 | Read the .blend file in the agent's workspace with Blender's Python module (bpy): list objects, face counts and materials, render a preview; decimate each object to a triangle budget (about 350k faces down to about 98k: face kept dense, hair and beard reduced most), triangulate, weld, export per object with its material name | 14 parts, 98k triangles, 4 materials; preview render matches the sculpture | Heavy decimation of the hair (112k to 12k faces) leaves a jagged crest in Revit | comparing the Revit export with the Blender render |
| v02 | Plan to send the mesh in compressed base64 chunks embedded in run_csharp code (32 chunks, 1.3 MB) | Not run | Embedding mesh data in code is too large and too costly per call | size estimate before the first call |
| v03 | Create a folder on the user's computer from Revit (Directory.CreateDirectory), ask the user for access to only that folder, write one binary file there, read it in Revit with File.ReadAllBytes | 2.2 MB file read in one call |  | (reproduces ARPL-GEO-0005 rule 1) |
| v04 | One DirectShape per Blender object: TessellatedShapeBuilder (Target Mesh, Fallback Salvage), per-face material ids, GetGeometricalObjects() called once for the report and again for SetShape | InvalidOperationException with an empty message | The build result hands over its geometry only once | try/catch with stack trace in a dry run (reproduces ARPL-GEO-0005 rule 3) |
| v05 | Export 3D views with ExportImage, ZoomType FitToPage; then levels and grids hidden, section box around the head | Head a few pixels high in a 1000 px image | FitToPage fits the whole model extent (level datums, other elements), not the section box | looking at the exported image |
| v06 | Fit each 3D view's crop box to the section box corners projected into the crop box transform; CropBoxActive true, CropBoxVisible false | Head fills the image |  | exported image |
| v07 | Owner: 'I see you used rebar cover' | Rebar Cover (CLEAR_COVER) is a built-in parameter of every Generic Model, because the category can host rebar; value comes from the template | Not set by the agent; harmless; a category without rebar hosting (for example Specialty Equipment) would avoid it | reading the element parameters |
| v08 | Owner: the goal is a native element that carries parameters for downstream specs (materials, type marks). Untyped DirectShapes have no type, so no type parameters. Rebuilt as DirectShapeType + DirectShape.CreateElementInstance | CreateElementInstance returned null | The definition id must be registered in DirectShapeLibrary first (FP84) | null check in a dry run |
| v09 | DirectShapeLibrary.AddDefinitionType(name, typeId), then CreateElementInstance and SetTypeId; old untyped parts deleted | One element of type 'sculpture head' with Type Mark, Description, Keynote, Assembly Code, Manufacturer, Model, Cost, URL editable; schedule shows Type Mark |  |  |
| v10 | Material Takeoff of Generic Models with material name, area, volume | Empty | Material takeoffs read solid geometry; a mesh DirectShape reports no material quantities | reading the schedule body |
| v11 | Three Material-type type parameters (hair, skin, eyes) as shared parameters in a new file: switch Application.SharedParametersFilename to it, create definitions, bind a TypeBinding to Generic Models in GroupTypeId.Materials, restore the previous file name in finally; set values; add fields to the schedule. First attempt built a name dictionary of all materials | Duplicate key exception: the template holds two materials with the same name; fixed by grouping by name | Name-based lookup ambiguity (FP31) | exception message |
| v12 | Recolour (owner: blue eyes, black hair, ashy grey skin). The source 'Eyes' material is also used by the ear and mouth parts, so a new iris material is assigned by source object name only. Appearance: duplicate a Generic appearance asset per material, edit generic_diffuse and generic_glossiness in AppearanceAssetEditScope (type names in Autodesk.Revit.DB.Visual must be fully qualified in the bridge) | Exported image: whole head translucent cyan | The element was selected in the user's Revit window; ExportImage draws the selection highlight (FP85) | reading the appearance asset (opaque, correct colour), then uidoc.Selection |
| v13 | Clear the selection, export again | Opaque, but one colour everywhere | Target Mesh merged all face sets into one Mesh carrying the first face's material (FP83) | reading Mesh.MaterialElementId per mesh: one mesh, one material |
| v14 | One TessellatedShapeBuilder per material, geometry lists concatenated, SetShape on type and instance | Five meshes, one per material, triangle counts match; hair, skin and blue irises display | Realistic view brightens strongly: a diffuse grey of 112 shows almost white | exported image |
| v15 | Darken diffuse colours (skin 66/65/63, hair 6/6/7) and export again | Colours read as asked; project saved |  | exported image compared with the request |

## Lesson
A sculpted mesh becomes a usable Revit object when it enters as one typed DirectShape (so type data exists for specs), is built with one mesh per material (so each material displays), carries specified materials as type parameters (because mesh geometry gives no material quantities), and is checked by exported images with nothing selected and the crop fitted to the object.

## Rule
1. Ask first what the object is for. For specification data (Type Mark, Description, specified materials) build a typed DirectShape from the start; untyped DirectShapes have no type parameters.
2. Source: read the mesh tool's file in the agent workspace (for Blender: pip package bpy), list objects, faces and materials, render a preview, decimate per object to a triangle budget (about 100k triangles in total worked in Revit 2024), keeping faces and fine features dense and reducing hair or drapery most; report the reduction to the user.
3. Payload: one binary file in a folder the user grants (create the folder from Revit, request access to that folder only), read with File.ReadAllBytes. Never embed mesh data in code.
4. Build: one TessellatedShapeBuilder per material (Target Mesh, Fallback Salvage); Target Mesh merges all face sets of one builder into one Mesh with the first face's material (FP83). Read GetGeometricalObjects() once per builder; concatenate the lists.
5. Type and instance: DirectShapeType.Create, SetShape; DirectShapeLibrary.AddDefinitionType(definitionId, typeId); DirectShape.CreateElementInstance(doc, typeId, category, definitionId, transform); SetTypeId; SetShape on the instance too. Without the library entry CreateElementInstance returns null (FP84).
6. Spec data: set Type Mark and Description; add Material-type type parameters for each specified material (shared parameters: switch SharedParametersFilename to the target file and restore it in finally; TypeBinding; GroupTypeId.Materials). Look materials up by name with duplicates handled (FP31). Do not promise a material takeoff: mesh gives none (FP06).
7. Materials: one Revit material per visible material; assign by source object where one source material serves several parts with different intent. Give each its own appearance asset: duplicate a Generic asset, set generic_diffuse and generic_glossiness in AppearanceAssetEditScope (fully qualify Autodesk.Revit.DB.Visual types in the bridge). Changing a material later changes the display; changing which material a face uses needs a rebuild (FP66).
8. Check: read back per Mesh its MaterialElementId and triangle count. Export images of dedicated 3D views with levels and grids hidden, a section box around the object and the crop box fitted to the section box corners in crop coordinates; clear the UI selection before exporting (FP85). Judge colours in the exported Realistic image, not by RGB values: Realistic brightens strongly.
9. Tell the user plainly: geometry is not editable in Revit, no joins or cuts, no material quantities; changes go back to the mesh tool and through this pipeline again. Generic Models show a built-in Rebar Cover parameter; choose another category if that matters.

## Validation
- One DirectShape instance with a type; Type Mark and Description read back; schedule row shows them with the material type parameters.
- Per Mesh: material and triangle count equal the source groups (here 5 meshes, 97.8k triangles).
- Bounding box equals the source extent (here 1.82 x 2.07 x 2.78 m).
- Exported Shaded or Realistic images with no selection show each material where the source puts it, compared with a render from the mesh tool.
