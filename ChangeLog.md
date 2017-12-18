# v1.0.0-alpha.10

## add
### redo/undo
support redo/undo whole state

### support material->color

## optimize
### support shared material
clone support share material by config






# v1.0.0-alpha.10
## add
### instance

add model matrix instance with basic material + basic render

support static, dynamic switch for optimize



## optimize
### transform
#### change defer update to immediate update 

### data oriented
#### remove transform, meshRenderer, geometry buffer

### give benchmark report
https://www.zybuluo.com/yangyc/note/983825



## edit
### refactor ecs architecture
extract admin, common, utils, helper

system<->data is many to many

## fix
### fix dispose component
now dispose data


# v1.0.0-alpha.9
## optimize
### share geometry
shared geometry share one buffer

cloneGameObject share geometry

### reduce bandwidth
only send u_vMatrix, u_pMatrix once per shader per loop






# v1.0.0-alpha.8
## add

### add glsl compiler

### support dispose gameObject

### support batch dispose gameObject

### support clone gameObject

### integrate with editor


# v1.0.0-alpha.7
## edit
### rewrite engine, pass "show box" demo
use reason(based on ocaml) + bucklescript(compiler) to rewrite engine!

### rewrite in functional programming way

### use jest instead of jasmine for unit test


##add 
### data driven render

##optimize 
### optimize transform, parent-child, render


# v1.0.0-alpha.6
## Add
### integrate with editor

### support hot load texture


# v1.0.0-alpha.5
## Add
### support defer shading
support ambient light, direction light, point light
scissor optimize

### support webgl2
support vao, ubo, glsl 3.0

## optimize
give benchmark report



# v1.0.0-alpha.4

## Add
### light
add ambient, direction, point light
### texture
add basic material->map
add light material->diffuse map, specular map

# v1.0.0-alpha.3

## Add
### support multi thread render
if browser not support render worker or sharedArrayBuffer, fall back to use single thread



# v1.0.0-alpha.2

## Edit
### rewrite in data-oriented design

### rewrite in functional programming

### rewrite renderer in data-driven way
extract render config files

## benchmark
benchmark test by compare wonder.js and threejs



# v1.0.0-alpha.1

now begin rewrite engine!

## Edit

### use es6 import/export instead of namespace

### use rollup to package

### extract mini engine source
only remain the code which is needed to "show a box"

### remove lib/, use it as npm package

### remove tool/, use it as npm package

### remove test/


# v0.9.0
## Add
### support skin animation
runtime support

fbx converter support parse skin data

### support mobile event
support touch event

add Point event to encapsulate mouse and touch event

### add gulp task->packageAll, packageLite, packageCustom

### add debug panel

### converter support embedded


## Edit
### move can-be-separated-from-engine logic and user-can-extended logic to extension/ folder

### fix many bugs


## Optimize

### not send color buffer data if geometry not has it



# v0.8.0
## Add
### add .fbx converter

### add .gltf converter

### support key frame->texture offset

### add sound component
support basic sound

use web audio first, then fallback to html5 audio



## Edit
### rewrite .wd scene graph
support binary files which store primitive datas(e.g. position,normal,indice...)

rewrite whole structure of .wd file


### rewrite .obj, .md2 converter

### change the way of loading user script file
now load user script file by using LoaderManager

## Optimze
### optimize event system
### optimize scene graph
only create gl texture object with the same texture data
### optimize converter
now the primitive datas of the converted .wd file only has the data which are used by indices



# v0.7.0

## Add
### Add Height Map Generator Tool
support Fault, MDP algorithm

### Improve Terrain
support mix map
support bump map
support get Terrain height

### Add Grass
support render in Grass Map way
support render in Grass Instance way

### Add GameObject LOD

### Add outdoor demo
add examples/demos/outdoor_scene/outdoor demo




# v0.6.2

## Add
### Add Pixel Render Test

### Add Scene Render Test
move most samples which is used for render to render test folder which is auto tested

```js
//run auto render test task
//note: now the render test is only passed in macbook pro retain screen, it may fail in other screen!
gulp renderTest
```

note: now the render test is only passed in my macbook pro retain screen, it may fail in other screen!

## Edit
### Support set pixelRatio by engine
now Main->setConfig support "useDevicePixelRatio" flag, if it's true, the pixelRatio will be setted by engine:
```js
wd.Main.setConfig({
    useDevicePixelRatio:true,
    ...
}).init();
```




# v0.6.1
## Add
### Support Sdf Font for Bitmap Font
### Support Multi Page for Bitmap Font
### Support Dash Line
### Support Billboard
support cylindrical billboard
support spherical billboard


# v0.6.0
## Add

### Support 3D Bitmap Font

### Support Line

### Support Arrow 


## Edit
### Import Chai Library For Assertion
### tsconfig.json Now Support "filesGlob" field
### Improve Compile
now remove filePath.d.ts
make .js.map work




# v0.5.8

## Add

### Support VAO extension

### Support Depth Texture

### Batch Update Component
now can update all entityObjects' components together to improve cache hit(data driven optimize)

### Support Set WebGLContext Params
now support set: alpha,depth,stencil,antialias,premultipliedAlpha,preserveDrawingBuffer

### Support Set RenderTargetTexture->renderRate

### Support Hardware Scaling

## Edit
### Update to Typescript@1.8.10 version 



# v0.5.7
## Add
### Merge gameObject

### Render queue sort
sort by renderGroup,renderPrority,shader,texture,vbo
add last used program cache to avoid use the same program
add last binded buffer,texture cache to avoid duplicate bind
add last sended uniform data cache to avoid duplicate send

### Add more benchmark test

## Edit
### Clone 
support the cloned gameObject share the geometry of the source gameObject

### Instance
batch draw objects if hardware not support instance


### Optimize city demo
reduce load time from 6s to 2s
reduce each frame from 13ms to 7ms

### Optimize benchmark_1000_basic_boxes test 
reduce load time from 7s to 1.5s
reduce each frame from 27ms to 16ms


# v0.5.6
## Add
### Instance
support batch draw call
if hardware not support instance extension, can fallback to draw one instance in on draw call
support interacting with other components(Octree,LOD,Shadow...)

### EntityObject add "clone" method
support clone gameObject, uiObject

## Edit
### Rewrite Shadow
extract Shadow component
support cast/receive instead of "renderList" with Light component
support shadow layer(one layer, one shadow map)
support add/remove shadow gameObject/layer at run time

### Optimize Collision Detect


### move sample/loader/loader_gltf_city.html sample to demo/

## Break Change
rename "copy" method to "clone"

# v0.5.5
## Add
### Water
support disturb by bumpMap
support reflection by reflectionMap
support refraction by refractionMap

## Break Change
### Add MirrorMaterial
light_mirror sample now use MirrorMaterial instead of BasicMaterial as the mirror's material
### BasicMaterial,LightMaterial remove "mirrorMap" attribute

# v0.5.4
## Add
### Terrain
support generate from height map
support layer texture

### Procedural Texture
support animate procedural texture
support custom procedural texture
add marble,cloud,grass,brick,fire,road,wood procedural texture

### Light Map
support light map

## Edit
### Custom Shader
change custom shader, read outer shader config file and outer glsl file

# v0.5.3
## Add
### Geometry LOD
discrete switch and range-base selection

### Break Change
#### remove core/EntityObject/Skybox
now user should create GameObject as the skybox object and add SkyboxRenderer to it, instead of directly create Skybox object.

# v0.5.2
## Add 
### city scene sample from .gltf file

## Optimize
### add benchmark test
test 1000 basic boxes
### optimize city scene to 60 fps

# v0.5.1
## Add
### loader
support load .gltf(not support skin)

### articulated animation
support articulated animation
support load articulated animation data from .gltf file

### support emission
LightMaterial support emission, emissionMap
## Break Change
enum class named with "E" prefix

# v0.5.0
add Octree
## Add
### Octree
support frustum cull, ray intersect, collision

##optimize
optimize CubemapRendererTargetRenderer, TwoDRenderTargetRenderer

# v0.4.0 
add more 2d ui element and event system
## Add
### more 2D UI
add Image,Button,ProgressBar,Button
add RectTransform
add anchor
InteractionUI(e.g. Button) can switch sprite transition and color transition

### Event System
add EventTriggerDetector
add Event Script

## Edit
use tsconfig.json
now GameObject is in GameObjectScene, UIObject is in UIObjectScene

## Break Change
rename Component->"gameObject" attr to "entityObject"


# v0.3.0
## Add
### Picking
- RayCast Picking

### font
- PlainFont

can load .ttf file
can draw 2d font

- BitmapFont

can load .fnt file
can draw bitmap font from .fnt file and bitmap file(e.g. .png file)
can operate single char(e.g. translate/rotate/scale single char)

## Edit
can bind mouse/keyboard event on specify dom

# v0.2.0
add collider and physics
## Add
- Collider

BoxCollider,SphereCollider,AABBShape,SphereShape

- Physics

RigidBody,Collision,Constraint,Compound

# v0.1.1
support Firefox of PC

# v0.1.0
Now it can only used for simple cases. It need more optimization and functions.