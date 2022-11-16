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
