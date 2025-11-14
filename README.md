# 15-466 Blender Exporters

These are the export scripts used in the base code for 15-466.
I've pulled them into their own repository to have a single up-to-date place to do maintenance, bugfixes, and the like.

(These started as scripts from 15-466-f25-base[whatever], which were branched many years ago from my TCHOW llc export scripts.)


These scripts were written by Jim McCann (jmccann@cs.cmu.edu) and are placed in the public domain.

## Usage

To export a file containing information about the layout of items in a collection `Collection` of the blender file `input.blend` to the file `output.scene`:

```
$ blender --background --python export-scene.py -- infile.blend:Collection outfile.scene
```

To export the meshes referenced by any object in the collection `Collection` of the blender file `input.blend` to the file `output.pnct`:
```
$ blender --background --python export-meshes.py -- infile.blend:Collection outfile.pnct
```

If you omit the `:Collection` part of the filename, the full scene collection (all collections in the scene) will be exported.


## Notes

Mesh export skips meshes and collection that start with `_`.
I believe this is a hold-over from when I was using these export scripts for my own game projects.
I'd use meshes starting with `_` for objects that represent, e.g., collision geometry or gameplay tags.
