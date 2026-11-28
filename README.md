# Procedure to test related commits :

Clone Godot repository then

```
git checkout 7c97c2977 # 4.8-rc1
git switch -c 4.8-rc-1-threaded-voxel-gi
git remote add TitanNano https://github.com/TitanNano/godot
git fetch TitanNano
```

Cherry-pick in order commits from the original [MR](https://github.com/godotengine/godot/compare/master...TitanNano:godot:jovan/voxel_gi_sub_thread_bake)

```
# Do not copy/past directly, check for the right commits in the original PR here:
# https://github.com/godotengine/godot/pull/116833/commits

git cherry-pick 7285ca00e7eb7a8c456cb48c964d31eeaef04a64
git cherry-pick f448d3961d41fae08cd83c4ba528ef89badc770a
```
compile

```
scons && scons target=template_release && scons target=template_debug
```

# Usage

Export the project then start the application.

```
  Press B - Bake in the main thread (blocking)
  Press O - Bake off the main thread (non-blocking)
  Press C - Bake in a Child process (non-blocking)
  Press I - Interrupt baking (Delete VoxelGI node)
  Press R - Interrupt baking (Renew VoxelGI node)
  Press D - Delete VoxelGI Data
```

__Note__: _Baking in a child process may not work from the editor._
