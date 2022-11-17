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

- An OpenVR API replacement DLL for the overlay, which implements primarily `IVROverlay` for composing overlay graphics, but also has minimal implementation of `IVRSystem` and `IVRCompositor` to keep existing overlay applications working. Other classes (eg: `IVRChaperone`) are mocked up to do nothing and only keep binary compatibility.

- An OpenXR API layer that is injected in the OpenXR "host" application. It receives connection from the overlay applications and serves the purpose of sharing resources (eg: swapchains for rendering overlays to) and state (eg: tracking data) as well as injecting the overlays as quad layers during `xrEndFrame()`.

![image](https://user-images.githubusercontent.com/69611560/202461460-cce2995c-5dfb-4db8-9e90-9bda48961f6f.png)
