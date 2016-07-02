This documents the release process of Edge.js based on [this](https://github.com/tjanczuk/edge/issues/433#issuecomment-228172769). 

## Prerequisites 

Edge.js has a dependency on [edge-cs](https://github.com/tjanczuk/edge-cs). Follow the release process for edge-cs before releasing Edge.js.  

## Overall build flow

Build is done on Windows since Windows binaries for .NET Desktop are shipping as part of NPM package for Edge.js. Binaries for Mono and/or .NET Core are built at the time edge.js is installed. 

## 1. Build NuGet package for Edge.js

The NuGet package enables:
* scripting of a specific version of Node.js from .NET Desktop applications, 
* scripting of .NET Core from Node.js applications. 

Update version number and description of the NuGet package in `src\double\Edge.js\project.json`. Then:

```
cd tools
build_double.bat 5.9.1
```

(the last is the version number of Node.js to support). 



## 2. Build Edge.js native assemblies (edge*native.node) using node-gyp based process  
## 3. Run all tests (test node->clr and clr->node scripting)  
## 4. Publish the nuget packages  
## 5. Update the references to nuget packages in the bootstrap project  
## 6. Publish Edge to NPM  