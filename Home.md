# Maya tools
There are two main sections in this repository which are Asset Pack and BamCrowdTools.

## Asset Pack

This is my prototype for automating the packaging, loading, and assembling of geometries, caches, and published data for Maya and the development is still in progress. The basic idea is to have in every scene some dynamic metadata that loads from a JSON file and is finally controlled by a UI which I will probably set up in QT.

### customPointNode plugin

This plugin will let the user create a building block unit of the assetPack. For now, this is a Maya proxy object.

### apCore script

This script will lay out the customPointNodes and set them up as assetPack nodes. This will contain the core functions to lay out and do major processing on all customPointNodes nodes.

## BamCrowdTools scripts

These are the scripts that were specific to an environment and don't have their dependencies setup

### Crowd Atoms Processor

This is a show-based tool that lets the user import animation, and rigs, bake the animation, and let the user export motion files. Get Entity which was a shader and export a playblast.

### Entities

My contribution to this API was significant mostly it was all my backend with the Golaem-devkit codes but the layout of the API was from my CG Supervisor. I worked on creating the functions using the glmSimulationCacheTool to get the position, orientation, and in-camera-frustrum to get entities in frustum to be cached out as an emitter for the same or another user to be used in a different shot using the cache-proxy-node class which was later used in other high-level tools maintained by me for the same studio.

### FBX Procedural Batch Fix

This was a batch fix script, which I wrote to update a local Maya geometry with FBX meshes and exported a blend shape fix for a sequence that required this.

### GMO Lister

This tool was to have let the user get Golaem motion files from the network. The user here needed to type in a filter first which reduced the search time quite a bit.

### Look At Random
This was a script I made to let the user create and randomize animated look-ats on a Golaem simulation letting control it with parameters such as distance offsets based on their relative positions and frequency based on frame length.
