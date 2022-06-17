This page describes what was needed to make pluvia work on macos with M1 chip. This might help others that need macos compatibility and can be the base for future changes in libgdx and gdx-gltf that will make them out of the box compatible with macos m1.

# Why is libgdx not compatible with macos?
This is needed when OpenGL 3+ features (e.g. multiple render targets) are used on mac, as mac only supports core profiles and those are not backward compatible.

# Why am I trying to support macos?
Pluvia is a free open source game based on open source libraries. There is no commercial targets to meet. I am targeting iOS and iPadOS in the future to learn how to release for these platforms. Macos is a kind of first step into that direction.

# What changes where needed to make libgdx work?
1. start pluvia with following parameter: -XstartOnFirstThread
2. default SpriteBatch shaders are not compatible with macos. Need to define new shaders to use.  
`batch2D = new CustomizedSpriteBatch(1000, ShaderCompatibilityHelper.mustUse32CShader() ? GL32CMacIssueHandler.createSpriteBatchShader() : null);`  
Code has been taken from https://github.com/eskalon/pancake

# What changes where needed to make gdx-gltf work?

1. ensure all shaders use shader version 150  
	`if (Context.getOeratingSystemType() == OperatingSystem.osx) {`  
		`ShaderProgram.prependVertexCode = "#version 150\n#define GLSL3\n";`  
		`ShaderProgram.prependFragmentCode = "#version 150\n#define GLSL3\n";`  
	`}`  

2. overwrite createPrefixBase of the PBRShaderProvider, as it tries to define shader version 130

3. fix depth.vs.glsl  
had to add following to the beginning
`#ifdef GLSL3`  
`#define attribute in`  
`#define varying out`  
`#endif`  

4. fix depth.fs.glsl  
had to add following at line 12  
`ifdef GLSL3`  
`#define varying in`  
`out vec4 out_FragColor;`  
`#else`  
`#define out_FragColor gl_FragColor`  
`#endif`  
had to replace `gl_FragColor` with `out_FragColor`

5. fix skybox.vs.glsl  
had to add following to the beginning  
`#ifdef GLSL3`  
`#define attribute in`  
`#define varying out`  
`#endif`  

6. fix skybox.fs.glsl  
had to add following at line 12  
`ifdef GLSL3`  
`#define varying in`  
`out vec4 out_FragColor;`  
`#else`  
`#define out_FragColor gl_FragColor`  
`#endif`  
had to replace `gl_FragColor` with `out_FragColor`


# What changes where needed to make gdx-vfx work?
tbd
