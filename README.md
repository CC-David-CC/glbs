# GLB asset library

Versioned 3D assets for PCBCraft, Scene Viewer, and Robot Workbench. The catalog contains the byte-for-byte web-tier GLBs from two pinned CodePawl datasets.

| Collection | Directory | Catalog | Models |
| --- | --- | --- | ---: |
| KiCad electronics | `electronics/kicad/<category>/<id>/` | [KiCad manifest](manifests/kicad-3d-glb.json) | 1,449 |
| Open Robots | `robots/codepawl-open-robots/<id>/` | [Robot manifest](manifests/open-robots-glb.json) | 30 |

Each manifest records the source dataset and revision, upstream and local paths, SHA-256, byte size, attribution, and license. KiCad entries retain the source STEP identifier and package metadata. Robot entries retain any upstream joint count and URDF path.

## Checkout

Install [Git LFS](https://git-lfs.com/) before cloning to download the GLBs with the checkout. To fetch only a collection, use Git LFS's include filter.

```sh
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/CC-David-CC/glbs.git
cd glbs
git lfs pull --include='electronics/kicad/**'
git lfs fsck --pointers
```

For a single model in WebOS, upload the downloaded GLB to Files. Open it with Scene Viewer, or use **Import robot** in Robot Workbench for an articulated robot. Use the manifest's `sha256` to verify a downloaded file.

## Sources and licenses

- KiCad 3D Model Library by KiCad Librarians and contributors, converted to GLB by CodePawl. [Upstream dataset](https://huggingface.co/datasets/codepawl/kicad-3d-glb) · [Attribution](licenses/kicad/LICENSES.md) · [CC BY-SA 4.0](licenses/kicad/CC-BY-SA-4.0.txt)
- Open Robots GLB by CodePawl and the original robot authors. The original license text for each robot accompanies the catalog. [Upstream dataset](https://huggingface.co/datasets/codepawl/open-robots-glb) · [Attribution and licenses](licenses/codepawl-open-robots/LICENSES.md)
