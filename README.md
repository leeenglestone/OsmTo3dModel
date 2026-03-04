# OsmTo3dModel

A C# [Polyglot Notebook](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.dotnet-interactive-vscode) that converts [OpenStreetMap](https://www.openstreetmap.org/) building data into a 3D model in GLB format.

It queries the [Overpass API](https://overpass-api.de/) for buildings within a specified bounding box, extracts footprint and height information, and uses [SharpGLTF](https://github.com/vpenades/SharpGLTF) to generate extruded 3D geometry exported as a `.glb` file.

> **Note:** This was vibe-coded quickly as a prototype — not production ready. The generated geometries are not optimised and could be simplified.

## Screenshot

![Screenshot of the generated 3D model](images/screenshot-1.png)

## Usage

1. Open `osm-to-3d.dib` in VS Code with the Polyglot Notebooks extension installed.
2. Set the `latitude` and `longitude` variables to your area of interest.
3. Run all cells — a `city.glb` file will be written to the current directory.

## Optimising with gltfpack

The generated `.glb` can be significantly reduced in size using [gltfpack](https://github.com/zeux/meshoptimizer/tree/master/gltf). More importantly it will reduce the number of nodes and draw calls.

Install globally via npm:

```bash
npm i gltfpack -g
```

Then run:

```bash
gltfpack -i city.glb -o city-optimised.glb
```

Note that once the model has been optimised using gltfpack, it will not open correctly in the Windows 3D Viewer (Don't ask me why). To get around this, I usually just import it into blender and re-export as .glb. Then the file once again opens in the Windows 3D Viewer.