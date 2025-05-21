## Getting Started

> [!TIP]
> You can check out this rough [getting started video](https://odysee.com/@binsk:9/u3d-tut-01:8) for an example setup walkthrough!
> 
> You can download the Upset3D local package to import into your project from the latest release in this repo.

This short guide will walk you through the simplest and most basic way to get a visual scene rendering with Upset3D. In order to complete this guide you will need:

* [GameMaker](https://gamemaker.io/en/download)
* [Blender](https://www.blender.org/download/)
* [Upset3D](https://github.com/Binsk/u3d-development/releases)

> [!WARNING]
> Make sure your GameMaker version is equal to or newer than the version specified in this repo's [README](https://github.com/Binsk/u3d-development/blob/master/README.md) file!

### Initial Import

To get started you should create a new empty project in GameMaker. Once inside of the editor and inside of your new empty project you will need to import all the Upset3D resources. This guide assumes you have downloaded Upset3D package from the releases section rather than cloned the repository.

Before you can import the necessary resources, you must make sure that you have GameMaker's `ProjectTool` package installed. You can install this through the package manager. Open this by selecting `Tools -> Package Manager` in GameMaker. In the new window that popped up there should be a drop-down labeled `Package source`, change the option to `GM Tools`. Now, on the left of the window you should see various entries prefixed with `project-tool-`. Select the one relevant to your system and click `Install` if it is not yet installed.

Once installed, you can import the Upset3D resources. Close the `Package Manager` window and select `Tools -> Import Local Package`. A window will pop up and display 3 folders:

* Included Files
* Demo
* Upset 3D

We only want the last one so click on `Upset 3D`, `Add`, and finally `Import`. At this point, you should have access to all Upset3D resources inside of your project.

### Example Blender Scene

In order to render something in 3D you need a shape, a light to illuminate the shape, and a camera to act as your view into the scene. All of this can be done manually through Upset3D classes and function calls, however it is much simpler to use a tool specifically designed for sorting these elements. We can then just import the result into Upset3D afterwards.

With this in mind, we will be using Blender to export a scene for us and then we will simply import it with Upset3D. Open up Blender and, by default, it will create a scene with all of these elements present. In Blender, select `File -> Export -> glTF 2.0`. Name the file `scene.glb` but, before pressing the `Export glTF 2.0` button we must explicitly tell Blender to include the light and camera with the export. If we do not then Blender will only export the cube mesh.

In the collapsible menu `Include` you should see the options `Cameras` and `Punctual Lights` under the `Data` section. Make sure both of these are checked and then you can export the file. Once exported, you should be able to import the file into your GameMaker project by moving the file into your project's `datafiles` folder.

> [!NOTE]
> Upset3D supports a number of glTF extensions, such as Punctual Lights, which makes this feature possible! Note that not all options available to Blender will be supported by Upset3D, however. Available and supported extensions are listed in the header of the class `GLTFLoader`. 

> [!NOTE]
> You can find your `datafiles` folder by clicking on the hamburger menu under GameMaker's `Asset Browser` section on the right, next to the search bar. There should be an option in the drop-down to view `Included Files` where you can then press `Show in File Manager`.

### Importing the Scene with Upset3D

All that is left is to import the scene with Upset3D and run the game. To do this we will need a room and an object. Go ahead and create a room as well as an empty object labeled `obj_controller`. Place this object somewhere inside of your room. Once this is done, open up your new object and add a code block into the `Create` event.

We will need to do a few things in this event:

1. Load in our scene and generate our model, light, and camera.
2. Create a controller that renders the scene automatically for us.
3. Attach our model to a body so it has a position, rotation, and scale.
4. Attach our body`, light, and camera to the controller.

At the top of the event, let's import our scene by using the GLTFBuilder class. This class loads in the scene off of your hard-drive and stores it in RAM. It then provides several functions for you to generate the necessary Upset3D classes that represent each element we want. Our code would look something like this:

```csharp
gltf = new GLTFBuilder("scene.glb"); // Create our loader and load our scene into RAM
model = gltf.generate_model(); // Generate ALL primitives and materials into a single Upset3D structure
light_array = gltf.generate_lights(); // Load all our lights into an array (we have 1)
camera_array = gltf.generate_cameras(); // Load all our cameras into an array (we have 1)

// Create the controller that will handle all the rendering!
// This is a pre-built controller included with Upset3D.
// It is located in Upset 3D -> Objects
var controller = instance_create_depth(0, 0, 0, obj_render_controller);
```

> [!TIP]
> The GLTFBuilder class has numerous functions for customizing imports but the high-level function `generate_model()` is the simplest, as it combines all shapes and materials into one structure automatically. You can discover these functions as well as all other classes and functions by looking at the class scripts in the resource folder(s) `Upset 3D -> Classes -> *`!

With our Upset3D structures generated, all that is left for our scene is to attach everything to the render controller. Once everything is attached our code will look like this:

```csharp
gltf = new GLTFBuilder("scene.glb"); // Create our loader and load our scene into RAM
model = gltf.generate_model(); // Generate ALL primitives and materials into a single Upset3D structure
light_array = gltf.generate_lights(); // Load all our lights into an array (we have 1)
camera_array = gltf.generate_cameras(); // Load all our cameras into an array (we have 1)

// Create the controller that will handle all the rendering!
// This is a pre-built controller included with Upset3D.
// It is located in Upset 3D -> Objects
var controller = instance_create_depth(0, 0, 0, obj_render_controller);

// Create a new Body that can contain our model. Lights and cameras inherit from
// the Body class directly, so they do not need to be attached manually like our
// model.
var body = new Body();
body.set_model(model);	// Assign our model to the body

// Attach everything to the render controller:
	// Attach the body
controller.add_body(body);

	// Attach all lights that we imported
for (var i = array_length(light_array) - 1; i >= 0; --i)
	controller.add_light(light_array[i]);
	
	// Attach our first camera. We can attach multiple cameras, but they need some
	// manual viewport adjustment to display all at once. So, for this demo, we
	// just want the first one.
for (var i = min(array_length(camera_array) - 1, 0); i >= 0; --i)
	controller.add_camera(camera_array[0]);
```

### Cleanup

Before we are done, we must make sure to free up any resources we aren't using once we are done with them! In our object, `obj_controller`, go ahead and add a code block to the `Cleanup` event. In this event we will manually free each resource we created. The code will look something like this:

```csharp
gltf.free();
model.free();
body.free();
for (var i = array_length(light_array) - 1; i >= 0; --i)
	light_array[i].free();

for (var i = array_length(camera_array) - 1; i >= 0; --i)
	camera_array[i].free();
```

> [!IMPORTANT]
> Some resources can be auto-managed or flagged to be auto-managed, but by default they are **not** and must be manually freed! You can learn more about how Upset3D manages memory in the [Garbage Collection](https://github.com/Binsk/u3d-development/wiki/Garbage-Collection#garbage-collection) section!

### Run the Thing!

At this point, we are finished! You should be able to run your project and it will display your cube from the viewpoint of the camera. 

> [!TIP]
> The default scene is a little dark. Try creating an ambient light through code and manually add it to the render controller!