This page describes what was needed to make pluvia work on macos with M1 chip. This might help others that need macos compatibility and can be the base for future changes in libgdx and gdx-gltf that will make them out of the box compatible with macos m1.
# Why am I trying to support macos?
Pluvia is a free open source game based on open source libraries. There is no commercial targets to meet. I am targeting iOS and iPadOS in the future to learn how to release for these platforms. Macos is a kind of first step into that direction.

# What changes where needed to make libgdx work?
1. start pluvia with following parameter: -XstartOnFirstThread
1. SpriteBatch shader not compatible with macos.

# What changes where needed to make gdx-gltf work?
1. SceneSkybox

# What changes where needed to make gdx-vfx work?