This documents the release process of Edge.js based on [this](https://github.com/tjanczuk/edge/issues/433#issuecomment-228172769). 

## Prerequisites 

Edge.js has a dependency on [edge-cs](https://github.com/tjanczuk/edge-cs). Follow the release process for edge-cs before releasing Edge.js if changes are needed.  

## Overall build flow

Build is done on Windows since Windows binaries for .NET Desktop are shipping as part of NPM package for Edge.js. Binaries for Mono and/or .NET Core are built at the time edge.js is installed. 

## 1. Build NuGet package for Edge.js

The NuGet package enables:
* scripting of a specific version of Node.js from .NET Desktop applications, 
* scripting of .NET Core from Node.js applications. 

**GOTCHA** Whenever changing Node.js version or updating a compiler version, the entry point to start@node function in the shared node.dll may change. The entry point number is baked into `src\double\Edge.js\dotnet\EdgeJs.cs` and must be updated.  

Update version number and description of the NuGet package in `src\double\Edge.js\project.json`. Then:

```
cd tools
build_double.bat 5.9.1
```

(the last is the version number of Node.js to support). 

## 2. Run CLR->node tests

Build`test\double\double_test\double_test.sln` after updating the Edge.js package with the newly built NuGet package (may need to create a local NuGet source to point the location of the built package), and re-run the tests.

## 3. Build Edge.js native assemblies for Windows .NET desktop

Review the list of Node.js versions to build in `tools\buildall.bat`. If the list changes, also create appropriate directory structure in `lib\native` and update version mapping in `lib\edge.js`. 

```
cd tools
buildall.bat
```

## 4. Run node->CLR tests 

**GOTCHA** Since the binaries in `build` now take precedence over the pre-built binaries in `lib\native`, in order to run tests for all node versions and flavors one must make sure `build` does not exist, e.g. with `move build build.bak`.

Test Edge.js desktop and core across all node versions and x86/x64:

```
tetst\testall.bat
```

For good measure also test desktop and core with currently installed node version:

```
set EDGE_USE_CORECLR=
npm test
set EDGE_USE_CORECLR=1
npm test
```

## 4. Publish the nuget packages  
## 5. Update the references to nuget packages in the bootstrap project  
## 6. Publish Edge to NPM  