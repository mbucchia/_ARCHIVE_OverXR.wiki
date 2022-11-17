Welcome to the OverXR wiki!

/!\ THIS IS WORK IN PROGRESS - NONE OF THE CONTENT OF THIS WIKI / PROJECT IS CURRENTLY MEANT FOR END USERS /!\

# Design decisions

## Use OpenVR API for overlay apps

We don't want to ask all overlay developers to port their app over.

We don't want to create fragmentation by creating a new OpenXR extension without support for the industry. 

We want to implement the minimum needed for today's overlay needs (eg: unlike `XR_EXTX_overlay` which is complex due to input routing and OpenXR extensions management).

## Minimize the amount of state in the OpenXR API layer

Some OpenXR host apps will go in and out of VR (eg: MSFS), and we don't want to "kill" all the overlays when that happens. We want the state to be in the overlay apps and carry over from an OpenXR session/app to the next one.

## Minimize the complexity of the code in the OpenXR API layer

The OpenXR host app is likely a full-size game that does a lot of complex things. We want to minimize the impact of the overlays to maximize compatibility with all OpenXR apps. We don't do any drawing/composition in the OpenXR API layer. We passthrough the graphics resources to the overlay app and we do rendering there.

# Proposed architecture

Two components:

- An OpenVR API replacement DLL for the overlay application, which implements primarily `IVROverlay` for composing overlay graphics, but also has minimal implementation of `IVRSystem` and `IVRCompositor` to keep existing overlay applications working. Other classes (eg: `IVRChaperone`) are mocked up to do nothing and only keep binary compatibility.

- An OpenXR API layer that is injected in the OpenXR "host" application. It receives connection from the overlay applications and serves the purpose of sharing resources (eg: swapchains for rendering overlays to) and state (eg: tracking data) as well as injecting the overlays as quad layers during `xrEndFrame()`.

![image](https://user-images.githubusercontent.com/69611560/202461460-cce2995c-5dfb-4db8-9e90-9bda48961f6f.png)

# Dataflow

The typical flow for drawing and injecting a layer into the OpenXR app is as follows:

![image](https://user-images.githubusercontent.com/69611560/202566129-b503d87b-9a8b-40d6-a8b6-9fe2f83daf39.png)

- Overlay application creates an overlay instance (`IVROverlay::CreateOverlay()`). The overlay driver opens an IPC connection to the OpenXR API layer.

- Overlay application sets the overlay metadata (eg: `IVROverlay::SetOverlayFlag()`, `IVROverlay::SetOverlayWidthInMeters()`) and tweaks rendering parameters (eg: `IVROverlay::SetOverlayAlpha()`). The overlay driver updates the local state.

- Overlay application sets the content of the overlay (`IVROVerlay::SetOverlayTexture()`).

  - The overlay driver determines whether a new swapchain is needed (eg: the resolution of the content has changed, or the color space has changed). It requests a new swapchain from the OpenXR API layer if necessary.

    - The OpenXR API layer creates a new swapchain, using the same graphics API as the OpenXR host application. It retrieves the images for the swapchain and exports them as `HANDLE`, then share them via IPC.

    - The overlay driver imports the swapchain images to D3D11 (native graphics API of the overlay driver).

  - The overlay driver requests the index of the swapchain image to use from the OpenXR API layer via IPC.

  - The overlay driver uses the local state to setup the full-screen quad shader that will be invoked next. This includes things like configuring the value to be written to the alpha channel.

  - The overlay driver draws the content of the overlay into the correct swapchain image.

  - The overlay driver sends an IPC message to indicate that the overlay is ready for presentation at the next opportunity. The message includes the latest metadata for the overlay (such as its position and rendering size).

  - The OpenXR API layer releases the swapchain image and update its state to ensure that the overlay will be draw as a quad layer on the next `xrEndFrame()`.

- The OpenXR API layer intercepts the next call from the OpenXR host application to `xrEndFrame()`.

  - The layers from the host application are passed-through as-is.

  - For each overlay to draw, the API layer appends a quad layer to the frame info, referencing the corresponding swapchain and including the necessary parameters (position and size). The most recently released swapchain image will be used for rendering.

# Tasks dependencies

## MVP

Triplets of tasks that can be lead in parallel by individual contributors.

Skill tracks: (a) OpenXR, (b) OpenVR, (c) Windows IPC, (d) Direct3D (beginner-intermediate), (e) OpenGL/Vulkan (beginner-intermediate)

Phase 1: Project setup

- [#1](../issues/1): Basic API layer project layout (a)
- [#10](../issues/10): Basic OpenVR driver project layout (b)
- [#6](../issues/6), [#8](../issues/8): Basic IPC design (a) (b) (c) (d)

Phase 2: Rendering overlays

- [#2](../issues/2), [#4](../issues/4): API layer swapchain & quad layers management (a) (d)
- [#12](../issues/12), [#14](../issues/14): OpenVR driver composition code (b) (d)
- [#9](../issues/9): API layer IPC, [#11](../issues/11): OpenVR driver IPC (c)

Phase 3: Running a real overlay app

- [#15](../issues/15): Tie loose ends in the OpenVR driver (b)
- [#17](../issues/17): Handle standy/reconnection to the API layer (c)
- [#18](../issues/18): Basic input support for interactions

Milestone: Run CrewChief in OpenXR/OpenComposite application.

## Next steps

- [#3](../issues/3): Direct3D 12 / OpenGL / Vulkan host apps support (d) (e)
- [#13](../issues/13): OpenGL overlay apps (d) (e) 
- [#16](../issues/16): TBD misc OpenVR utility APIs
- [#20](../issues/20): Installer project 
- [#21](../issues/3): Launcher/wrapper application
- [#7](../issues/7): Input IPC design (a) (b) (c)
- [#5](../issues/5), [#19](../issues/19): Controller input support for interactions (a) (b)
