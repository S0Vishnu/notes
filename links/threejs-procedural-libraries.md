# Three.js Procedural Repositories

A researched catalogue of repositories that generate geometry, environments, characters, materials, or simulations for Three.js. The projects use Three.js directly or generate data/assets that can be integrated into a Three.js scene. Three.js and React Three Fiber (R3F) are the rendering foundation and are not repeated as entries.

This is a broad GitHub research list, not a claim that every repository ever published has been found. It includes libraries, standalone generators, demos, and experimental projects. Check maintenance, license, package availability, and compatibility before production use. Some projects are pre-release or are reference implementations rather than reusable packages.

| Repository | What it does |
|---|---|
| [ProceduralTerrains](https://github.com/ZyFou/ProceduralTerrains) | GPU-driven terrain studio and reusable Three.js terrain runtime: tiled and streamed infinite terrain, cube-sphere planets, biomes, water, underwater effects, volumetric clouds, painting, LOD, and GLB export. |
| [THREE.Terrain](https://github.com/IceCreamYou/THREE.Terrain) | Procedural heightmap terrain generation for Three.js, with terrain shaping and geometry utilities. |
| [Procedural-Terrain](https://github.com/PaulaMihalcea/Procedural-Terrain) | Infinite tiled terrain using Perlin, Simplex, and Diamond-Square noise. |
| [threejs-terrain-generator](https://github.com/HackettYam/threejs-terrain-generator) | Browser-based procedural terrain generator. |
| [Procedural World Generation](https://github.com/davudk/procedural-world-generation) | Planet-scale world generation with tectonic plates, erosion, rivers, lakes, climate, biomes, glaciers, fjords, and spherical worlds; raw WebGL2 output rather than a Three.js package. |
| [ProceduralPlanets](https://github.com/ZyFou/ProceduralPlanets) | Procedural terrestrial planets, gas giants, and stars with GPU terrain, quadtree LOD, oceans, atmosphere, volumetric clouds, and weather. |
| [threejs-procedural-planets](https://github.com/dgreenheck/threejs-procedural-planets) | Procedural planet generation with terrain and atmosphere effects. |
| [Roamwright](https://github.com/enestaylan/roamwright) | Three.js worldbuilding engine for seeded landscapes, rivers, weather, daylight, bridges, structures, crowds, and walk/fly exploration. |
| [ProceduralTerrains forks and variants](https://github.com/topics/procedural-terrain?l=javascript) | Discovery page for related JavaScript terrain generators and forks; inspect each project individually. |
| [WaterThreeJS](https://github.com/achrefelouafi/WaterThreeJS) | Procedural ocean and beach scene with Gerstner waves, reflections, refraction, foam, caustics, underwater lighting, sand, island, palms, birds, and volumetric clouds. |
| [OceanThreejs](https://github.com/achrefelouafi/OceanThreejs) | Ocean renderer using FFT and Gerstner waves, wave spectra, foam, PBR shading, and GPU compute shaders. |
| [Three.js Water Pro](https://github.com/rohfosho/water) | WebGPU ocean renderer using FFT/JONSWAP wave simulation, cascaded waves, foam, underwater effects, infinite-water LOD, and procedural sky; commercial license. |
| [Tideline](https://github.com/ProfRino/tideline) | Procedural ocean-and-sky playground with Gerstner waves, reflections, refraction, volumetric clouds, atmospheric scattering, underwater scenery, rain, and lightning. |
| [ocean](https://github.com/jbouny/ocean) | Real-time Three.js water shader for ocean or smaller water surfaces; older Three.js-era implementation. |
| [Threejs-water-shader](https://github.com/davidllona/threejs-water-shader) | GPU water surface with procedural wave displacement, Perlin-noise detail, depth coloring, and foam. |
| [water-three-js](https://github.com/skywalkerqqq/water-three-js) | Procedural ocean and interactive beach scene with sky, clouds, caustics, sand, island, palms, birds, and underwater effects. |
| [Oceanis](https://github.com/Armin-000/realtime-weather-waves) | Real-time ocean and atmosphere visualization driven by weather and marine data. |
| [ThreeJsSimpleOcean](https://github.com/abenoharukas/ThreeJsSimpleOcean) | Three.js ocean project with sky, clouds, sun/time-of-day additions, and screen-space reflections. |
| [volumetric-clouds](https://github.com/leoawen/volumetric-clouds) | Scalable volumetric cloud generator using Three.js, GLSL, procedural density textures, adjustable cloud shapes, PBR lighting, and god rays. |
| [Three.js Sky example](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/objects/Sky.js) | Atmospheric sky dome with Rayleigh/Mie scattering and sun positioning; official Three.js addon example. |
| [Procedural-Cities](https://github.com/lanmower/Procedural-Cities) | Procedural road-network growth, city-block/plot extraction, and extruded buildings. |
| [Procedural-City-Generator](https://github.com/photonlines/Procedural-City-Generator) | Procedural city blocks allocated using Perlin noise. |
| [citygen](https://github.com/hxtnv/citygen) | Procedural towns with roads, junctions, sidewalks, and buildings. |
| [cityscape](https://github.com/anuvgupta/cityscape) | Procedural city skyline with configurable building counts, clusters, and height categories. |
| [BuildingGeneratorThreeJS](https://github.com/achrefelouafi/BuildingGeneratorThreeJS) | Parametric Hong Kong-style building generator ported from Blender Geometry Nodes, with configurable floors, footprint, windows, facade parts, and instanced assets. |
| [threejs-building-architecture](https://github.com/aldoyh/threejs-building-architecture) | TypeScript procedural building generator with configurable facade and building-part placement. |
| [procedural-city](https://github.com/thepearson/procedural-city) | Procedural road networks and street markings generated with shaders, inspired by rule-based city-generation methods. |
| [Monster Mash terrain editor](https://github.com/07prajwal2000/terrain-editor) | Terrain, lakes, rivers, road networks, junctions, city features, barriers, and nature editor for an open-world driving scene. |
| [humanoid-kit](https://github.com/jbcom/humanoid-kit) | Parametric human figures for Three.js/R3F, using a deformable base mesh and shape recipes; pre-release/API in development. |
| [humans-threejs](https://github.com/mudiadamz/humans-threejs) | Low-poly instanced human crowds with procedural appearance variation, actions, posing, and GPU deformation; uses base GLB body models. |
| [threejs-procedural-animals](https://github.com/majidmanzarpour/threejs-procedural-animals) | Runtime-generated animals built from signed-distance fields, with rigging, skinning, fur/feathers/scales, IK locomotion, actions, seeds, and LOD. |
| [critters](https://github.com/TrentSterling/critters) | Procedural stylized creatures built from fused SDF primitive shapes with shader-based procedural animation. |
| [vegetation](https://github.com/yomotsu/vegetation) | Seeded procedural trees, rocks, pebbles, grass, and flowers with generated textures, colliders, Web Worker generation, and multiple LODs. |
| [L-System-Trees](https://github.com/FrancescoGradi/L-System-Trees) | Interactive L-system tree and bush generation with editable grammar and branching parameters. |
| [l-system-threejs](https://github.com/tigerabrodi/l-system-threejs) | L-system tree generator with stochastic rules, branch/leaf geometry, wind animation, deterministic seeds, and GLTF/GLB export. |
| [fantasy-trees](https://github.com/petershk/fantasy-trees) | Procedural fantasy tree generator with species rules, trunks, roots, foliage, vines, procedural textures, and GLB export. |
| [tree-fun-experiment](https://github.com/tigerabrodi/tree-fun-experiment) | L-system tree and forest generator with multiple species, GPU wind, instanced foliage, chunking, and LOD. |
| [based-tree-editor](https://github.com/vertinski/based-tree-editor) | Interactive L-system-like tree generator with adjustable branching, taper, leaves, and saved tree parameters. |
| [lsystem-tree](https://github.com/julien-riel/lsystem-tree) | L-system editor for procedural trees and plants, growth animation, seasonal changes, bark textures, and GLB export. |
| [3d-lsystem-simulation](https://github.com/Kryphus/3d-lsystem-simulation) | Procedural plant growth simulation with trees, undergrowth, wind, and growth animation. |
| [three-bvh-csg](https://github.com/gkjohnson/three-bvh-csg) | Boolean union, subtraction, and intersection operations on Three.js meshes. |
| [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) | Bounding-volume hierarchy for fast mesh raycasting, spatial queries, and geometry operations. |
| [meshline](https://github.com/pmndrs/meshline) | Thick lines and tubes rendered as mesh geometry. |
| [three.quarks](https://github.com/Alchemist0823/three.quarks) | GPU-friendly particle-system framework for Three.js, including emitters, modifiers, and effects. |
| [simplex-noise](https://github.com/jwagner/simplex-noise.js) | Seedable Simplex noise functions useful for terrain, clouds, textures, and procedural placement. |
| [Delaunator](https://github.com/mapbox/delaunator) | Fast 2D Delaunay triangulation for terrain meshes, spatial partitioning, and polygon workflows. |
| [Earcut](https://github.com/mapbox/earcut) | Fast polygon triangulation for generating flat surfaces and extruded shapes. |
| [Martinez polygon clipping](https://github.com/w8r/martinez) | Polygon intersection, union, difference, and XOR operations for procedural layouts. |
| [Three.js geometry addons](https://github.com/mrdoob/three.js/tree/dev/examples/jsm/geometries) | Official geometry tools including extrusion, lathe, tube, parametric, convex, and text geometry. |
| [Troika](https://github.com/protectwise/troika) | Signed-distance-field text and text-related geometry/rendering utilities. |
| [postprocessing](https://github.com/pmndrs/postprocessing) | Post-processing effects such as bloom, depth of field, and screen-space effects; effects rather than geometry generation. |
| [React Three Rapier](https://github.com/pmndrs/react-three-rapier) | Rapier physics integration for Three.js/R3F scenes, useful for physics-driven procedural simulations. |
| [cannon-es](https://github.com/pmndrs/cannon-es) | JavaScript rigid-body physics engine for interactive Three.js scenes. |
| [ThreeJS Generator](https://github.com/wearywas/threejs-generator) | AI-assisted workbench that creates editable Three.js assets from text, adds procedural controls, and exports GLB. |
| [solar-system](https://github.com/alexnixon1228-dev/solar-system) | Procedural solar system with generated planet textures, starfield, rings, asteroid belt, and orbital motion. |

